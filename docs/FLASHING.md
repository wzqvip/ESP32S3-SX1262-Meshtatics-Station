# 烧录固件 — T-mesh (ESP32-S3 N8R2 + E22-900M33S)

---

## ⚠️ 先看这一条：插哪个 USB 口

**这块板子上有两个 USB-C，只有一个是数据口。**

| USB-C 位置 | 用途 | 能烧录吗 |
| --- | --- | --- |
| **载板（T-mesh PCB）上的 USB-C** | 接 PD 诱骗模块取 12 V 电 | ❌ **不能**。网表确认它没有 D+/D− 数据线，纯供电 |
| **Pico 模块自己的 USB-C** | ESP32-S3 **原生 USB-Serial/JTAG**（USB D+/D−） | ✅ **就是插这个** |

> 载板那个 USB-C 接的是 `PDC004` PD 诱骗模块，作用是从 PD 充电器协商出 12 V 给整板供电。
> 它和烧录完全无关 —— 插错了电脑上不会出现串口，容易误以为板子坏了。

**Pico 模块的 USB-C 在模块本体上**（不是载板边缘那个）。ESP32-S3-Pico 是插在载板上的邮票孔模块，顺着模块找它自己的 USB-C 座。

> **这块是复制版 Pico，不是原版 Waveshare**：它的 USB-C 直连 ESP32-S3 的
> USB D+/D−（`GPIO19/GPIO20`），**没有 CH343P 之类的 USB 转串口芯片**。
> 清单里 `Datasheet/ESP32-S3-Pico-SCH.pdf` 是原版资料（里面有 CH343P），
> 不适用于这块复制版的 USB 部分。实际接线以
> `docs/hardware-schematic/pico-clone-full-schematic.jpg` 为准。

---

## 1. 怎么进下载模式

`docs/hardware-schematic/pico-clone-full-schematic.jpg` 上是复制版 Pico 的实际电路：

- USB-C 的 D+/D− 直接进 ESP32-S3 的原生 USB-Serial/JTAG（`GPIO19/GPIO20`）
- **SW1** = `RESET`（`CHIP_PU` / EN）
- **SW2** = `BOOT`（`GPIO0`）
- 原理图里还有 Q1/Q2（由 DTR/RTS 控制 `CHIP_PU`/`BOOT`），但那是引到
  **H3 排针**的外部串口下载电路，**原生 USB-C 不经过它**

所以烧录走原生 USB-Serial/JTAG：

- 通常 esptool 可以直接自动进下载模式并写入（本次实测 OK）
- 如果自动进不去：**按住 SW2(BOOT) 不放 → 按一下 SW1(RESET) → 松开 SW1 → 松开 SW2**，
  然后执行烧录命令时加 `--before no-reset`（否则 esptool 会再复位一次，把板子踢出下载模式）
- 写完后 **不要依赖 RTS 复位**：原生 USB-Serial/JTAG 下 esptool 收尾的
  `Hard resetting via RTS pin...` 可能失败并抛 `PermissionError(13)`。
  所以用 `--after no-reset`（`tools/flash.ps1` 已这样设置），然后**拔插一次 USB**
  或**按一下 SW1(RESET)** 启动新固件

---

## 2. 一次性的准备工作

```powershell
# 查找 Pico 的串口（插上 Pico 的 USB-C 后执行）
Get-CimInstance Win32_PnPEntity |
  Where-Object { $_.Name -match 'COM\d+' } |
  Select-Object Name, DeviceID | Format-Table -AutoSize
```

期望看到一个类似 **`USB 串行设备 (COM62)`** 的设备（Windows 对原生 USB CDC 的通用名字；
Linux 下通常是 `/dev/ttyACM0`，macOS 是 `/dev/cu.usbmodem*`）。**记下这个 COM 号**，下面要用。

> 如果什么都没出现：
> - 换一根**能传数据**的 USB 线（很多线是纯充电线）
> - 确认插的是 Pico 模块的 USB-C（不是载板的 PD 口）
> - 原生 USB-Serial/JTAG **不需要 CH343 驱动**；Windows 10/11 自带 USB CDC 驱动
> - 如果设过「静默/串口被占用」，关掉串口工具再试

### 准备 esptool

**最省事的办法：直接用 PlatformIO 自带的那份**（装过 PlatformIO 就一定存在）：

```powershell
# 确认能用
& 'D:\meshtastic-build\pio-core\penv\Scripts\esptool.exe' version
```

如果你的 PlatformIO 装在别处，把路径换成你自己的 `pio-core\penv\Scripts\esptool.exe`。

也可以单独装一份：

```powershell
py -3.12 -m pip install esptool
# 之后用:  python -m esptool ...
```

> 下文示例统一写成 `esptool`，实际执行时替换成上面任一种调用方式。
> 如果你用 `tools/flash.ps1`，它会自动找到，不用管这些。

---

## 3. ⚠️ 首次烧录前必须整片擦除

这一版固件用的是 **N8R2 的 8 MB 分区表**（`default_8MB.csv`）。

**如果你之前刷过 16 MB 布局的构建**（比如早期那版，或者直接用了默认的
`esp32-s3-pico` 板级配置），分区地址变了 —— NVS 区不在原来的位置。
**如果你之前刷过 4 MB 分区表**，`app0` 只有 1.25 MB，而本固件 app 约 2.29 MB，
只烧 app 会直接报 `Image length ... doesn't fit in partition length ...` 并无限重启。
不擦除直接烧，会出现：

- 已保存的 Meshtastic 配置读到垃圾数据
- 节点 ID 异常 / 反复重启 / 配置改不动
- 或上面的 `Image length doesn't fit` 启动错误

```powershell
# 整片擦除（把 COM5 换成你的实际端口）
python -m esptool --chip esp32s3 --port COM5 erase-flash
```

> **什么时候不用擦**：全新没刷过的芯片，或者你之前刷的就是 8 MB 布局的构建。
> 拿不准就擦 —— 代价只是配置要重新设一遍。
> 只烧 app（`0x10000`）要求设备**已经是 8 MB 分区表**；不确定就烧 factory 到 `0x0`。

---

## 4. 烧录

仓库里 `firmware/` 有三个镜像：

| 文件 | 用途 |
| --- | --- |
| `tmesh-s3-e22-factory.bin` | **合并镜像，从 `0x0` 烧**。首次烧录 / 擦除后用这个 |
| `tmesh-s3-e22-app.bin` | 仅应用镜像，**从 `0x10000` 烧**。只更新程序时用 |
| `tmesh-s3-e22-littlefs.bin` | 文件系统镜像 |

### 方式 A：factory 镜像（推荐，最简单）

```powershell
python -m esptool --chip esp32s3 --port COM5 --baud 921600 `
  write-flash 0x0 "firmware\tmesh-s3-e22-factory.bin"
```

一个文件搞定 bootloader + 分区表 + 应用，不用管各自的偏移。

### 方式 B：只更新应用（保留配置，最常用）

```powershell
python -m esptool --chip esp32s3 --port COM5 --baud 921600 `
  write-flash 0x10000 "firmware\tmesh-s3-e22-app.bin"
```

> ⚠️ **只烧 app 的前提是设备里已经是 8 MB 分区表**（`app0` = 3.3 MB）。
> 如果之前烧过别的固件（尤其是 4 MB 分区，`app0` 只有 1.25 MB），
> 只烧 `0x10000` 的 app 会得到：
>
> ```
> E (398) esp_image: Image length 2290416 doesn't fit in partition length 1310720
> E (398) boot: OTA app partition slot 0 is not bootable
> ```
>
> 然后无限重启。**处理：改烧 factory 到 `0x0`**（会覆盖 bootloader 与分区表，
> 清掉 NVS 配置，需重新在 App 里设 region/频道）：
>
> ```powershell
> python -m esptool --chip esp32s3 --port COM62 --after no-reset `
>   write-flash 0x0 "firmware-tmesh-s3-e22-...factory.bin"
> ```
>
> 之后设备会按 8 MB 分区表正常工作（`app0` = 0x330000）。

### 方式 C：用辅助脚本

仓库里带了 `tools/flash.ps1`，会自动找 COM 口和 esptool：

```powershell
# 自动检测端口 + 整片擦除 + 烧 factory
.\tools\flash.ps1 -Erase

# 指定端口，只更新应用
.\tools\flash.ps1 -Port COM5 -Mode app
```

---

## 5. 如果用 PlatformIO 构建（集成烧录）

```powershell
$env:PLATFORMIO_CORE_DIR='D:\meshtastic-build\pio-core'
& 'D:\meshtastic-build\venv\Scripts\pio.exe' run -e tmesh-s3-e22 -t upload -d 'D:\meshtastic-build\firmware'
```

PlatformIO 会自己对 `board_upload.flash_size = 8MB` 和 `esptool` 参数做处理。
但**它不会替你擦除** —— 分区表变化的那一次，仍然要先手动 `erase-flash`。

---

## 6. 烧录后的第一个判断点

接串口看日志（115200）：

```powershell
# 用 PlatformIO
& 'D:\meshtastic-build\venv\Scripts\pio.exe' device monitor -e tmesh-s3-e22 -d 'D:\meshtastic-build\firmware'
```

**要找的这一行**：

```
Set DIO2 as RF switch, result: 0
```

- 出现且 `result: 0` → `SX126X_DIO2_AS_RF_SWITCH` 生效，射频开关配置正确 ✅
- **没出现，或 result 非 0** → 射频开关没配上，收发都会废

紧接着应该看到射频初始化成功、开始收包。其它要验证的项见
`docs/MESHTASTIC-VARIANT.md` 第 5 节（U4 跳线、发射电流、RX 灵敏度、I2C 设备扫描）。

---

## 7. 常见问题

| 现象 | 原因 / 处理 |
| --- | --- |
| PC 上完全不出现串口 | ① 插错口了（插到载板的 USB-C）② USB 线是纯充电线 ③ 缺 CH34x 驱动 |
| **出现多个串口，不确定用哪个** | 见下方"怎么确定是哪个口" |
| `Failed to connect to ESP32-S3: No serial data received` | 自动复位没成功，或插的是别的设备 → 见下方排查 |
| 报 `This chip is ESP32-C3, not ESP32-S3` | **插错设备了**。这个口上是另一颗芯片，不是本板 |
| `The chip is busy` / 串口被占用 | 关掉串口监视器 / Meshtastic 客户端 / 其它串口工具，再试 |
| 烧完起不来、反复重启 | 分区表不匹配 → 执行第 3 节的 `erase-flash` 后重烧 factory |
| 串口不停刷 `Image length ... doesn't fit in partition length ...` / `No bootable app partitions` | 只烧了 app（`0x10000`）而设备还是旧分区表（如 4 MB 的 1.25 MB app 槽）→ 直接烧 **factory 到 `0x0`**；不必先 erase（会清 NVS 配置） |
| 能烧进去但收不到包 | 查 U4 跳线是否短接（见 `HARDWARE-REVIEW.md` 第 1 节） |

### 怎么确定是哪个口

插拔法最可靠：

```powershell
# 1. 先列出当前所有串口
[System.IO.Ports.SerialPort]::GetPortNames() | Sort-Object

# 2. 拔掉 Pico 的 USB-C

# 3. 再列一次，消失的那个就是它
[System.IO.Ports.SerialPort]::GetPortNames() | Sort-Object
```

或者直接让 esptool 挨个试（只读 MAC，不写任何东西，安全）：

```powershell
foreach ($p in 'COM11','COM13') {
  & 'D:\meshtastic-build\pio-core\penv\Scripts\esptool.exe' --chip esp32s3 --port $p read-mac
}
```

**认对的特征**：能读出 `Chip is ESP32-S3` 和 MAC 地址的那个口就是本板。
如果报 `This chip is ESP32-C3` 或别的型号，那是另一个设备，换下一个口。

### `No serial data received` 的排查顺序

1. **先确认芯片认对** —— 如果它连"芯片型号"都没报出来，说明这个口上不是 ESP32-S3。
2. **关掉所有占用串口的程序**（串口助手、Meshtastic 客户端、PlatformIO monitor）。
3. **手动进下载模式**：按住 SW2(BOOT) → 点一下 SW1(RESET) → 松开 SW1 → 松开 SW2，
   然后**不要加任何自动复位参数**：
   ```powershell
   & $esptool --chip esp32s3 --port COM11 --before no-reset read-mac
   ```
   这样能确认"手动进下载模式 + 通信"这条路是通的。
4. **降低波特率**：`--baud 115200`。
5. **换 USB 线和 USB 口**（优先主板后置 USB 口，避开前面板和 USB HUB）。

> ⚠️ 注意：ESP32-S3 的原生 USB-Serial/JTAG 用的是 `GPIO19/GPIO20`，
> **这两个脚在载板的 40 脚引出里没有** —— 它们只在 **Pico 模块自己的 USB-C** 上。
> 所以烧录/串口必须插 Pico 的 USB-C，走原生 USB-Serial/JTAG；
> 载板 40 脚上也没有 UART0 的 CH343P 路径（复制版原理图里没有 CH343P）。
> 插载板的 USB-C 是 PD 取电口，没有数据线。

---

## 8. 本节结论来源

不是照抄通用教程，是从这块板的实际设计文件核对出来的：

| 结论 | 依据 |
| --- | --- |
| 载板 USB-C 无数据线，纯供电 | `FlyingProbeTesting.json` 全部 386 焊盘的网络名里**没有任何 USB 数据网络**（D+/D−） |
| 载板 USB-C 接 PD 诱骗 | 网表 `$1N26 = {PD1.2, D1.1}`，PD1 = `PDC004-PD诱骗模块` |
| Pico 的 USB-C 走原生 USB-Serial/JTAG | `docs/hardware-schematic/pico-clone-full-schematic.jpg`：USB D+/D− 接 ESP32-S3 的 `GPIO19/GPIO20`；实测 Windows 枚举为 `USB 串行设备 (COMx)` |
| SW1/SW2 按键 | 同上：`SW1` = `RESET`（`CHIP_PU`），`SW2` = `BOOT`（`GPIO0`）；Q1/Q2 的 DTR/RTS 是 H3 排针的外部串口电路，原生 USB-C 不经过它 |
| 必须用 8 MB 分区表 | 板子是 ESP32-S3 **N8R2**；`boards/esp32-s3-pico.json` 默认写的是 16 MB |
