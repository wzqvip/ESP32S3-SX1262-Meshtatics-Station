# 文档索引

本目录（`docs/`）是 T-mesh 项目的完整文档。原 `Review/` 目录已改名并整理：
固件镜像与 Meshtastic 变体源码移到 `firmware/`，烧录脚本移到 `tools/`。

## 快速开始

1. **烧录**：按 [`FLASHING.md`](FLASHING.md) 操作，或用
   `.\tools\flash.ps1 -Erase`（factory 镜像 + 整片擦除）。
2. **测试**：按 [`TESTING.md`](TESTING.md) 的顺序验收到可用节点。

## 文档分类

### 烧录与测试

| 文档 | 内容 |
| --- | --- |
| [`FLASHING.md`](FLASHING.md) | USB 选择、原生 USB-Serial/JTAG、分区表、factory/app 镜像、常见问题 |
| [`TESTING.md`](TESTING.md) | 完整测试流程：硬件自检 → 烧 Meshtastic → App 配置 → 射频/GPS/传感器/功耗 |
| [`HARDWARE-SELFTEST.md`](HARDWARE-SELFTEST.md) | `hw-selftest/` 的逐项自检结果与结论 |
| [`../hw-selftest/`](../hw-selftest/) | 独立硬件自检工程（不依赖 Meshtastic） |
| [`../gps-diag/`](../gps-diag/) | GPS 引脚方向/波特率实测诊断工程 |

### 硬件与设计

| 文档 | 内容 |
| --- | --- |
| [`HARDWARE-REVIEW.md`](HARDWARE-REVIEW.md) | 载板原理图/网表复核、电源树、遗留问题 |
| [`board_tmesh.h`](board_tmesh.h) | 板级引脚定义（通用参考） |
| [`hardware-schematic/`](hardware-schematic/) | 复制版 ESP32-S3-Pico 原理图（含 USB / flash 部分） |
| [`NANO-G1-VS-THIS-BOARD.md`](NANO-G1-VS-THIS-BOARD.md) | 与 Nano G1 Explorer 的逐项差异 |
| [`../PCB/`](../PCB/) | 原理图、PCB、网表、BOM、Gerber |
| [`../Photos/`](../Photos/) | 实物照片 |

### 固件与 Meshtastic

| 文档 / 目录 | 内容 |
| --- | --- |
| [`../firmware/`](../firmware/) | 预编译镜像（factory/app/littlefs）与 Meshtastic 变体源码 |
| [`../firmware/meshtastic-variant/`](../firmware/meshtastic-variant/) | `variant.h`、`platformio.ini`、板级 JSON、BMI160 驱动、上游改动副本 |
| [`MESHTASTIC-VARIANT.md`](MESHTASTIC-VARIANT.md) | 变体适配、构建、功率配置与踩坑 |
| [`BMI160-DRIVER.md`](BMI160-DRIVER.md) | BMI160 驱动说明、寄存器、检测顺序、上游 PR 状态 |
| [`GPS-FIX-SOLVED.md`](GPS-FIX-SOLVED.md) | GPS 引脚方向与 ATGM336H NMEA 兜底 |
| [`PSRAM-FIX-SOLVED.md`](PSRAM-FIX-SOLVED.md) | PSRAM 启动崩溃的根因与处理 |
| [`TX-POWER-AUDIT.md`](TX-POWER-AUDIT.md) | E22-900M33S 9 dBm 输入限制与功率安全审计 |
| [`FEATURES-AND-LIMITS.md`](FEATURES-AND-LIMITS.md) | 手机 App 可见/可控功能与限制 |
| [`CURRENT-STATUS.md`](CURRENT-STATUS.md) | 当前状态与已知取舍 |
| [`UPSTREAM-CONTRIBUTION.md`](UPSTREAM-CONTRIBUTION.md) | 如何把驱动提交到 `meshtastic/firmware` |

## 目录结构

```
.
├─ docs/                     ← 本目录（原 Review/）
│  ├─ FLASHING.md
│  ├─ TESTING.md
│  ├─ HARDWARE-REVIEW.md
│  ├─ board_tmesh.h
│  ├─ hardware-schematic/
│  └─ ...
├─ firmware/                 ← 镜像与 Meshtastic 变体
│  ├─ tmesh-s3-e22-factory.bin
│  ├─ tmesh-s3-e22-app.bin
│  ├─ tmesh-s3-e22-littlefs.bin
│  └─ meshtastic-variant/
│     ├─ tmesh-s3-e22/{variant.h,platformio.ini}
│     ├─ boards/tmesh-s3-e22.json
│     ├─ bmi160-driver/
│     └─ upstream-modified/
├─ tools/                    ← 烧录与串口辅助脚本
├─ hw-selftest/              ← 硬件自检工程
├─ gps-diag/                 ← GPS 诊断工程
├─ PCB/  Datasheet/  Reference/  Photos/
└─ README.md
```
