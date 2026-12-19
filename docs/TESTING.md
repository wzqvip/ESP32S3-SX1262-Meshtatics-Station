# 测试流程（完整版）

从裸板到“可用的 Meshtastic 节点”的完整验证顺序。烧录命令细节见
[`FLASHING.md`](FLASHING.md)；硬件设计与引脚见
[`HARDWARE-REVIEW.md`](HARDWARE-REVIEW.md) / [`board_tmesh.h`](board_tmesh.h)。

> 本流程是在两块 T-mesh 板上实际跑过的顺序，日志判据来自实测。先做自检，再烧
> Meshtastic，最后测射频/GPS/传感器/功耗。

---

## 0. 准备

### 硬件

- T-mesh 载板 + ESP32-S3-Pico 复制版模块（ESP32-S3 **N8R2**：8 MB flash）
- E22-900M33S（2 W）LoRa 模块 + 868/915 MHz 天线（**先接天线再发射**）
- ATGM336H 5N GPS 模块（带天线，尽量放窗外）
- GY-BMI160、GY-BMP280、PCF8563、0.96" SSD1306 OLED
- USB-C 数据线，插在 **Pico 模块自己的 USB-C**（不是载板的 PD 口）
- 至少第二块同频/同预设的 Meshtastic 节点，用于收发测试
- 可选：USB 功率计（测待机/发射电流；2 W 发射峰值约 1.2 A）

### 软件

- Windows + PowerShell（脚本为 PowerShell）
- Python + PlatformIO（本仓库构建环境使用 Python 3.12 虚拟环境）
- esptool（`tools/flash.ps1` 会自动从 PlatformIO 的 `penv` 里找）
- 串口工具（可用 `tools/serial-report.ps1` / `tools/serial-watch.ps1`）

### 仓库里的关键文件

| 路径 | 用途 |
| --- | --- |
| `firmware/tmesh-s3-e22-factory.bin` | 合并镜像（bootloader + 分区表 + app），从 `0x0` 烧 |
| `firmware/tmesh-s3-e22-app.bin` | 仅应用，从 `0x10000` 烧（设备已是 8 MB 分区表时） |
| `firmware/tmesh-s3-e22-littlefs.bin` | 文件系统 |
| `firmware/meshtastic-variant/` | 变体源码、板级 JSON、BMI160 驱动、上游改动副本 |
| `tools/flash.ps1` | 自动找端口/esptool 的烧录脚本 |
| `hw-selftest/` | 独立硬件自检固件（不依赖 Meshtastic） |
| `tools/serial-report.ps1` | 抓串口日志并分类统计 |

---

## 1. 前置检查（上电前）

1. **U4 跳线已短接**：DIO2 → TXEN；U4 开路时射频模块恒在软件关断，收发全废。
2. **天线已接**，且不是 433 MHz 天线。
3. **供电**：载板 USB-C（PD 诱骗 12 V）或 DC 座；5 V 轨由 MP2482 降压。
4. 先确认没有短路/焊锡桥（尤其 U15 OLED 供电焊桥、U12 BMI_3V 焊桥）。
5. 插 **Pico 模块自己的 USB-C**，设备管理器应出现 `USB 串行设备 (COMx)`。

> ⚠️ 2 W 发射电流约 **1200 mA**（33S 规格），原设计按 30S 的 650 mA 评估。
> 放开 2 W 之前先确认 MP2482、电感和 5 V 走线的余量。

---

## 2. 阶段 A：硬件自检（推荐先做）

独立工程 `hw-selftest/` 不依赖 Meshtastic，用来区分“硬件问题”和“固件问题”。

```powershell
# 1) 编译（PlatformIO 环境可按本机路径调整）
$env:PLATFORMIO_CORE_DIR='D:\meshtastic-build\pio-core'
& 'D:\meshtastic-build\venv\Scripts\pio.exe' run -d hw-selftest

# 2) 烧 factory 到 0x0（自检会覆盖 Meshtastic，确认后自行重烧回来）
$e='D:\meshtastic-build\pio-core\penv\Scripts\esptool.exe'
& $e --chip esp32s3 --port COM62 --after no-reset `
    write-flash 0x0 hw-selftest\.pio\build\selftest\firmware.factory.bin

# 3) 复位/拔插后抓串口（115200）
.\tools\serial-report.ps1 -Port COM62 -Seconds 16
```

**通过判据：**

- 芯片识别为 `ESP32-S3`，flash 8 MB
- PSRAM 自检可用（自检工程单独启用 PSRAM，与 Meshtastic 的 PSRAM 策略不同）
- I2C：`PCF8563` @ `0x51`、`BMI160` @ `0x68`（`CHIP_ID=0xD1`）、`BMP280` @ `0x76`（`ID=0x58`）
- GPS 串口能收到 NMEA 语句（模块持续输出即可，不要求已定位）
- WS2812 能依次点亮红/绿/蓝
- OLED 若已焊接，应能在 I2C 扫描中出现；未焊时该项失败不代表故障

> 自检会重新烧录自检固件。做完后**记得重新烧 Meshtastic factory**（见下一节）。
> 详细的历史自检结果见 [`HARDWARE-SELFTEST.md`](HARDWARE-SELFTEST.md)。

---

## 3. 阶段 B：烧录 Meshtastic

### 推荐：直接烧仓库自带的 factory 镜像

```powershell
# 方式 1: 使用辅助脚本 (会自动找 COM 口和 esptool)
.\tools\flash.ps1 -Erase
# 或指定端口
.\tools\flash.ps1 -Port COM62 -Erase
```

`-Erase` 自动执行：整片擦除 → 烧 `firmware/tmesh-s3-e22-factory.bin` 到 `0x0`。

```powershell
# 方式 2: 手动 esptool
python -m esptool --chip esp32s3 --port COM62 --after no-reset `
  write-flash 0x0 "firmware\tmesh-s3-e22-factory.bin"
```

**重要：**

- **不要只烧 app 到旧分区表**。如果串口出现
  `Image length ... doesn't fit in partition length ...` / `No bootable app partitions`，
  说明设备里不是 8 MB 分区表；直接烧 **factory 到 `0x0`**（会重置 NVS/配置）。
- **factory 重刷会清除 App 里的配置**（节点名、region、频道、密钥），需要重新设置。
- 写完后用 `--after no-reset` 不会自动重启；**拔插 USB-C** 或按一下 **SW1(RESET)**
  启动新固件。原生 USB-Serial/JTAG 下 RTS 硬复位可能报 `PermissionError(13)`，属正常现象。

### 只更新应用（保留配置）

```powershell
# 仅当设备已经是 8 MB 分区表时可用
.\tools\flash.ps1 -Port COM62 -Mode app
# 等价于: write-flash 0x10000 firmware\tmesh-s3-e22-app.bin
```

### 从源码构建（可选）

1. clone `meshtastic/firmware`（默认分支 `develop`）。
2. 把 `firmware/meshtastic-variant/tmesh-s3-e22/` 放到
   `variants/esp32s3/diy/tmesh-s3-e22/`，
   把 `firmware/meshtastic-variant/boards/tmesh-s3-e22.json` 放到 `boards/`。
3. 按 [`MESHTASTIC-VARIANT.md`](MESHTASTIC-VARIANT.md) 的说明把
   `PCF8xRTC` 库依赖加到 `platformio.ini`。
4. `pio run -e tmesh-s3-e22`。
5. 烧 `.pio/build/tmesh-s3-e22/firmware-*.factory.bin` 到 `0x0`。

> ⚠️ Meshtastic 必须使用 **`EBYTE_E22_900M33S`**（不是 `EBYTE_E22_900M30S`），
> 否则会把 SX1262 芯片推到 +22 dBm，远超 33S 的 9 dBm 输入上限，**可能烧 PA**。
> 变体里已有编译期断言拦这个。

---

## 4. 阶段 C：首次启动判据（串口 115200）

```powershell
.\tools\serial-report.ps1 -Port COM62 -Seconds 20
```

### 应该看到

```
SSD1306 found at address 0x3c
PCF8563 found at address 0x51
BMI160 found at address 0x68
BMP-280 found at address 0x76
acc_info = 90
AccelerometerThread::init ok
SX126x init result 0
Set DIO2 as RF switch, result: 0
SX1262 init success
BLE Advertising started
```

以及：

- `SX126x init result 0` / `SX1262 init success`
- `Set DIO2 as RF switch, result: 0` ← **射频开关配置正确**；缺失或非 0 则收发会废
- `Requested Tx power: 30 dBm; Device LoRa Tx gain: 25 dB`
  → `Final Tx power: 5 dBm`（33S 的 25/8 表；`Final Tx power` 是**芯片侧**功率）
- `Motion MotionSensor port: Wire address: 0x68 type: 90`
- 若显示 `GPS power state OFF -> ACTIVE` / `Use GPIO8 for GPS RX` / `Use GPIO9 for GPS TX` 正常

### 注意

- 第一次启动 `PCF8563 read failed (oscillator stopped)` 是正常现象（RTC 未校时前停振）；
  定位/授时后会写入时间。
- GPS 模块若完全不响应探测，可能报 `No GNSS Module`；本板 ATGM336H 只输出 NMEA，
  需要 `docs/GPS-FIX-SOLVED.md` 里说明的 NMEA 兜底或已缓存的 probe。
- 若串口不动、反复重启，先看 [`FLASHING.md`](FLASHING.md) 的分区不匹配一节。

---

## 5. 阶段 D：App 配置

连上 BLE（Meshtastic App）后设置：

1. **Region = US**（出厂/重刷后是 `UNSET`，不设置不能正常发射）
2. 频道/预设：`LongFast`（默认）或测试用 `LongTurbo`；另一端必须一致
3. Position：`GPS enabled`（并决定是否开启位置共享；默认所有频道关闭共享）
4. 节点名/角色按需要设置
5. 如果要 A/B 对通，确保两台设备 **region、频道、预设、PSK** 完全一致

> factory 重刷后 NVS 被清空，这些都要重新设置。

---

## 6. 阶段 E：功能测试

### 6.1 I2C / 传感器

从启动日志确认 4 个设备：

| 地址 | 器件 | 判据 |
| --- | --- | --- |
| `0x3c` | SSD1306 OLED | `SSD1306 found at address 0x3c` |
| `0x51` | PCF8563 RTC | `PCF8563 found at address 0x51` |
| `0x68` | BMI160 | `Register value from 0x68: 0xd1`，`acc_info = 90`，`AccelerometerThread::init ok` |
| `0x76` | BMP280 | `Register value from 0x76: 0x58`，`BMP-280 found at address 0x76` |

环境遥测：

- 日志出现 `[EnvironmentTelemetry] BMP280 getMetrics`；
- App 的 Telemetry 页面能看到温度/气压（取决于分享设置）。
- BMI160 只用于「双击当按钮 / 敲击唤醒屏幕」，**不会**在 App 里显示 x/y/z 原始值；
  它没有磁力计，所以没有罗盘航向。
- 首次上电看 OLED 是否显示 LoRa 界面；BOOT 键单击切帧、长按 500 ms 打开菜单。

### 6.2 射频收发

1. 两端都设好相同 region/频道/预设。
2. 在 A 发一条文本或从 App 发送；在 B 的日志里确认收到：
   `Lora RX ...` / `Packet RX`；看 `rxSNR`、`rxRSSI`。
3. 确认发送端有 `Set DIO2 as RF switch, result: 0` 和 `Power output set to ...`。
4. 若收不到：检查 U4 短接、region 是否 `UNSET`、两端预设是否一致、天线是否接好。
5. 测试中不要用两个高功率节点近距离对射（阻塞功率 10 dBm）。

### 6.3 GPS

1. 天线放室外/窗边，等冷启动（几十秒到几分钟）。
2. 日志应能看到：`NMEA GPS time set ...`、`New GPS pos@...`、`Sats=...`、`Took ...s to get lock`。
3. App 的 Position 页面应显示卫星数/位置（如果启用了位置共享）。
4. 若长期 `No GPS lock` / `Sats=0`：检查天线、GPS 模块供电、`GPS_RX_PIN 8 / GPS_TX_PIN 9`。
5. 测试时第一次捕捉到过：`NMEA GPS time set 2026-12-19 21:06:04`，但 45 秒内尚未定位；
   冷启动属正常，继续等待或换开阔处。

### 6.4 按钮 / OLED / BLE

- **单击 BOOT**：切换屏幕帧
- **长按 BOOT（约 0.5 s）**：打开菜单/选择
- 日志里长按会看到 `[UserButton] LONG PRESS RELEASE AFTER ...`
- OLED：点亮并显示 LoRa/位置等界面（若未焊接则跳过）
- BLE：`BLE Advertising started`，App 能连接并读写 config

### 6.5 RTC

- 首次上电 `PCF8563 read failed (oscillator stopped)` 正常；
- GPS 校时后时间应持久化；如模块有纽扣电池，断电后时间保留。

### 6.6 功耗/电流

| 状态 | 参考值 | 说明 |
| --- | --- | --- |
| 待机（USB 供电、无定位、无发射） | 约 **78 mW**（17.2 mA @ 4.56 V，实测） | 两块板之一实测；屏幕/负载不同会有差异 |
| 2 W 发射峰值 | 约 **1200 mA**（33S datasheet） | 需功率计确认；**未在整机满功率验证** |
| RX 工作 | 待测 | 与预设/射频活动有关 |

测量建议：

- 在 Pico 的 USB-C 与供电源之间串 USB 功率计，记录空闲/发射瞬间；
- 用另一台同频节点触发 TX，或 App 触发发送；看峰值电流与电压跌落；
- 5 V 轨（MP2482 输出）必须能承受 1.2 A 峰值而不掉压重启；
- 本板原设计按 30S 的 650 mA 评估，放开 2 W 前先确认供电余量。

---

## 7. 验收清单

- [ ] 硬件自检主要项通过（PSRAM/I2C/GPS NMEA/WS2812）
- [ ] Meshtastic factory 烧录成功，启动无重启循环
- [ ] `Set DIO2 as RF switch, result: 0`
- [ ] `SX1262 init success`，功率表为 33S（`Tx gain 25 dB`）
- [ ] `SSD1306` / `PCF8563` / `BMI160` / `BMP-280` 均被识别
- [ ] `BMI160 found at address 0x68` + `AccelerometerThread::init ok`
- [ ] App 可连接 BLE 并配置 region/频道
- [ ] 两台节点能互相收发消息
- [ ] GPS 能授时并定位（Sats > 0，有 lat/lon）
- [ ] BOOT 键单击/长按正常；OLED 正常
- [ ] 待机/发射电流已测量，5 V 轨无重启
- [ ] 2 W 满功率前确认供电余量与当地法规

---

## 8. 常见问题

| 现象 | 处理 |
| --- | --- |
| 串口刷 `Image length ... doesn't fit in partition length ...` / `No bootable app partitions` | 只烧了 app 且旧分区表不匹配 → 烧 factory 到 `0x0`（会清 NVS） |
| 烧完不启动、反复重启 | 分区表/镜像不匹配；用 `tools/flash.ps1 -Erase` 或 factory 镜像 |
| `PCF8563 read failed (oscillator stopped)` | 首次上电正常；GPS 校时后恢复 |
| `No GNSS Module` / 长期无定位 | 检查 GPS 天线/供电、确认使用支持 NMEA 的 GPS 驱动/固件；见 `GPS-FIX-SOLVED.md` |
| 日志无 `BMI160` / `acc_info` 不是 90 | 确认 BMI160 在 `0x68`、I2C 供电、固件包含 BMI160 驱动（See `BMI160-DRIVER.md`） |
| 收不到包 | region 是否 `UNSET`、两端预设/频道/PSK 是否一致、U4 是否短接、天线 |
| App 看不到传感器/位置 | 对应模块在 App 里启用；位置共享默认关闭，需要在主频道开启 |
| 端口不出现 | 插 Pico 自己的 USB-C；换能传数据的线；检查设备管理器里的 `USB 串行设备` |

---

## 9. 相关文档

- [`FLASHING.md`](FLASHING.md) — 烧录细节、端口选择、分区问题
- [`HARDWARE-SELFTEST.md`](HARDWARE-SELFTEST.md) — 自检结果与说明
- [`MESHTASTIC-VARIANT.md`](MESHTASTIC-VARIANT.md) — 变体构建与配置验证
- [`HARDWARE-REVIEW.md`](HARDWARE-REVIEW.md) — 板级设计复核与遗留硬件问题
- [`BMI160-DRIVER.md`](BMI160-DRIVER.md) — 加速度计驱动
- [`GPS-FIX-SOLVED.md`](GPS-FIX-SOLVED.md) — GPS 引脚与 NMEA 兜底
- [`TX-POWER-AUDIT.md`](TX-POWER-AUDIT.md) — 9 dBm 输入限制与功率安全
- [`CURRENT-STATUS.md`](CURRENT-STATUS.md) — 当前状态与未完成项
