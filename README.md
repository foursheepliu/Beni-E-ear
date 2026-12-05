<div align="center">

# 🟠 Beni-E-ear

**给 Mondo Robotics Beni 机器人做一对会动、会听、无线化的电子耳朵**

*Wireless FOC-driven, acoustic-sensing motorized ears for the Beni robot — inspired by the crisp faceted silhouette of the official Beni ears.*

[![GitHub Pages](https://img.shields.io/badge/🌐_项目主页_&_3D交互爆炸图-foursheepliu.github.io/Beni--E--ear-F26522?style=for-the-badge)](https://foursheepliu.github.io/Beni-E-ear/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](./LICENSE)
[![Mentioned in Awesome Beni](https://awesome.re/mentioned-badge.svg)](https://github.com/Mondo-Robotics/awesome-beni)

<br/>

![Beni-E-ear 360° 旋转爆炸图](./assets/exploded-spin.gif)

*▲ `Ear_Shell_V3`（Beni 橙）整机 360° 旋转爆炸图：顶面 7×M2 沉头螺丝 · 橙色一体化外壳 · MT6701 编码器板 · 601419P 锂电池 · 主 PCB · 1503 无刷电机 · 底部 3×M2 圆头螺丝*

> 🌐 **推荐打开 [Beni-E-ear 在线项目主页](https://foursheepliu.github.io/Beni-E-ear/)**：支持 **WebGL 3D 自由拖拽旋转、一键滑块爆炸/合拢、双版本 PCB 对比与交互式 BOM 成本查看**！

</div>

---

## 💡 动机说明

1. **情绪表达与生物感**：耳朵可以很大程度上提高机器人的生物性——当我们看到小猫小狗竖起耳朵或耷拉耳朵时，一眼就能读懂它们的情绪。同样，我希望 Beni 也能用耳朵来表达自己。
2. **官方耳朵的局限**：目前官方耳朵的折面质感非常好，但只能固定向上，且塑料卡扣容易损坏，旋转时还有可能卡住头部。
3. **让可爱变成可动**：社区里已经出现了很多可爱有趣的定制耳朵（特别是那个铰链耳朵），但我还是希望 Beni 能拥有一对真正可以**主动受控运动**的电子耳朵。

---

## 🧠 设计理念

1. **全无线、少走线改装**
   不希望在改装时给 Beni 引入过多走线，因此单耳内置 **ESP32-S3** 作为主控并通过 **BLE 蓝牙**接收动作指令，同时内置 **1S 锂电池与 USB-C 充电模块**。由于目前无法直接接入官方主控，后续计划在帽子内部额外放置一块 ESP 作为协调主控（帽子内部空间很充裕，方便塞入更多扩展模块）。
2. **内置双耳麦克风，探索立体声场**
   在每只耳朵内部加入数字 I²S 麦克风（**INMP441**），左右耳配合实现立体声源方向检测（实际效果待实测；官方硬件似乎也有类似潜力，但目前尚未开放）。
3. **极致紧凑、致敬原厂质感**
   在装下无刷电机、FOC 驱动、磁编码器、电池与无线主控的前提下尽可能压缩体积，外壳采用 **Beni 标志性橙色 + 一体化连续大折面**设计，让改装后的耳朵更有趣也更像原厂件。

---

## ✅ 目前进度与安排

- [x] 完成原理图和 PCB 的绘制、打板，准备测试
- [ ] 完成 FOC 闭环控制
- [ ] 完成立体声场测试
- [ ] 迭代优化 PCB 板

> ⚠️ **免责与交流说明**：本人在硬件方面水平一般，电路与结构请**谨慎参考**；如果发现任何问题或有更好的改进建议，非常欢迎提 Issue / PR 一起交流！

---

## 🛠️ 硬件方案（双版本完整开源）

本项目在同一个嘉立创 EDA 专业版工程 [`hardware/easyeda-pro/Beni-E-ear-All-Boards.eprj2`](./hardware/easyeda-pro/Beni-E-ear-All-Boards.eprj2) 中提供**两套完全通过原生 ERC（0/0/0）与 5 mil PCB DRC（0 报错）**的主控方案，且共享同一块 **MT6701QT SSI 磁编码器子板**（6P 0.5 mm FPC 接口完全一致）：

| 维度 | 方案 A：`Beni-E-ear`（分立超薄版） | 方案 B：`Beni-E-ear XIAO`（XIAO 集成版） |
|---|---|---|
| **主控核心** | `ESP32-S3-MINI-1-N4R2` 裸模组（天线区 U 形挖空） | `Seeed Studio XIAO ESP32-S3 Plus`（`102010671`） |
| **FOC 电机驱动** | TI `DRV8311HRRWR`（3×PWM + 内部电流采样） | TI `DRV8311HRRWR`（3×PWM + 内部电流采样） |
| **角度反馈** | 独立 `MT6701QT-STD` 14-bit SSI 子板（FPC 连接） | 独立 `MT6701QT-STD` 14-bit SSI 子板（FPC 连接） |
| **声学感知** | 板载 `INMP441` 底部进音 I²S 数字麦克风 | 板载 `INMP441` 底部进音 I²S 数字麦克风 |
| **电源管理** | 独立 `TP4065`（~40 mA）+ `TPS2116` 自动切换 + `HX8001` 3.3V | 复用 XIAO 板载 USB-C 与 `SGM40567` 充电路径 |
| **贴片数量** | 69 颗（适合 SMT 或有热风枪/热台经验） | **仅 23 颗、全顶层单面贴装**（手工焊接极其友好） |
| **单耳估算总价** | **约 ¥81.70**（ESP32-S3-MINI 按实购 ¥17 计） | **约 ¥98.70** |
| **制造文件** | [工程文件](./hardware/easyeda-pro/Beni-E-ear-All-Boards.eprj2) · [已验证 Gerber](./hardware/fab/Gerber_Beni-E-ear_Discrete_V1.zip) | [合板工程](./hardware/easyeda-pro/Beni-E-ear-All-Boards.eprj2) · [独立工程](./hardware/easyeda-pro/Beni-E-ear-XIAO-Standalone.eprj2) |

### 📐 原理图与 PCB 3D 预览

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./hardware/pcb-renders/discrete-3d-top.png" alt="分立版 3D 顶面"/><br/>
      <b>方案 A：Beni-E-ear 分立超薄版（顶面 3D）</b>
    </td>
    <td align="center" width="50%">
      <img src="./hardware/pcb-renders/discrete-3d-bottom.png" alt="分立版 3D 底面"/><br/>
      <b>方案 A：Beni-E-ear 分立超薄版（底面 3D · 极简丝印）</b>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./hardware/pcb-renders/xiao-3d-top.png" alt="XIAO 版 3D 顶面"/><br/>
      <b>方案 B：Beni-E-ear XIAO 集成版（顶面 3D）</b>
    </td>
    <td align="center" width="50%">
      <img src="./hardware/pcb-renders/xiao-3d-bottom.png" alt="XIAO 版 3D 底面"/><br/>
      <b>方案 B：Beni-E-ear XIAO 集成版（全平底面 3D）</b>
    </td>
  </tr>
</table>

<details>
<summary>🔎 点击展开查看三张高清原理图（分立版 / XIAO 版 / MT6701 编码器子板）</summary>

- **方案 A 分立超薄版原理图**：[`hardware/schematics/schematic-discrete.png`](./hardware/schematics/schematic-discrete.png)
  ![分立版原理图](./hardware/schematics/schematic-discrete.png)
- **方案 B XIAO 集成版原理图**：[`hardware/schematics/schematic-xiao.png`](./hardware/schematics/schematic-xiao.png)
  ![XIAO 版原理图](./hardware/schematics/schematic-xiao.png)
- **MT6701QT 磁编码器子板原理图**：[`hardware/schematics/schematic-encoder.png`](./hardware/schematics/schematic-encoder.png)
  ![编码器原理图](./hardware/schematics/schematic-encoder.png)

</details>

---

## 🧱 3D 结构与外壳（`Ear_Shell_V3`）

- **外观造型**：Beni 同款活力橙色一体化外壳（`66.79 × 32.37 × 13.30 mm`），耳尖采用 `37.95°` 顺滑大斜切消去臃肿感，外扩包覆整块 PCB 边缘直落底面 `Z = 0`，侧面不露板边与贴片。
- **装配紧固**：顶部 7 颗 **M2 90° 沉头孔**（配 M2 沉头螺丝平齐锁合），底部 3 颗 **M2 圆头螺丝**从 PCB 背面向上锁入壳内隐藏盲孔，外部折面完整无外凸螺柱。
- **干涉与打印验证**：在 Fusion 360 中与装配内全部 **310 个内部实体**逐一布尔求交 **0 干涉（0 mm³）**，13 mm 垂直扣装路径无碰撞；STL 已验证水密流形，推荐**顶面朝下倒扣 PLA 打印**（0.12–0.16 mm 层高）。

<table>
  <tr>
    <td align="center" width="33%"><img src="./assets/shell-v3-iso.png" alt="V3 外观轴测"/><br/><b>外观轴测（Beni 橙 + 沉头螺丝）</b></td>
    <td align="center" width="33%"><img src="./assets/shell-v3-side.png" alt="V3 正侧视图"/><br/><b>流线耳尖侧视轮廓</b></td>
    <td align="center" width="33%"><img src="./assets/shell-v3-section.png" alt="V3 内部剖面"/><br/><b>电池 / 编码器 / USB-C 剖面</b></td>
  </tr>
</table>

**CAD 模型下载**：
- 🖨️ 可直接切片打印 STL：[`cad/Beni-E-ear-shell-v3.stl`](./cad/Beni-E-ear-shell-v3.stl)
- 📐 可编辑外壳 STEP：[`cad/Beni-E-ear-shell-v3.step`](./cad/Beni-E-ear-shell-v3.step)
- 🧩 整机装配 STEP（含外壳/螺丝/主板/编码器/电池/电机）：[`cad/Beni-E-ear-assembly-v3.step.zip`](./cad/Beni-E-ear-assembly-v3.step.zip)
- 🔩 分层 STL（供 3D 展示与二次开发）：[`cad/parts/`](./cad/parts/)

---

## 📋 完整 BOM 清单与成本概览

> 不含扬声器；`ESP32-S3-MINI-1-N4R2` 按实购价 **¥17** 计；完整立创编号 CSV 与逐行明细请查看 [**`bom/BOM-Summary.md`**](./bom/BOM-Summary.md)。

### 1. 电机、电池、结构与外购件（单耳）

| 物料 | 规格说明 | 数量 | 参考单价 | 小计 | 备注 |
|---|---|---:|---:|---:|---|
| [1503 无刷电机](https://e.tb.cn/h.jKdEa14B7dzXKnM?tk=SqRi67bFFNk) | 3.7V 三相平底无出轴，Ø18×11 mm | 1 | ¥12.00 | ¥12.00 | FOC 板直驱，**无需**另买 1503 电调 |
| [中顺芯 601419P 锂电池](https://e.tb.cn/h.jKdDlAat1eH3dG8?tk=Yw9y67bDRB7) | 1S 3.7V 100mAh 30C（带保护板，22×15×6.5 mm） | 1 | ¥7.80 | ¥7.80 | 建议充电电流 ≤ 40–50 mA |
| 6P 0.5 mm FPC 排线 | 30–50 mm，连接主板 `J302` ↔ 编码器 `FPC1` | 1 | ¥0.50 | ¥0.50 | 磁编码器信号传输 |
| 径向充磁钕磁铁 | Ø6 × 2.5 mm N35/N52 径向充磁 | 1 | ¥0.50 | ¥0.50 | 贴于电机转子中心对准 MT6701 |
| M2 沉头螺丝（顶部） | M2 × 4 mm 90° 沉头内六角 | 7 | ¥0.10 | ¥0.70 | 顶面平齐锁紧外壳与编码器/结构孔 |
| M2 圆头螺丝（底部） | M2 × 5 mm 圆头/盘头螺丝 | 3 | ¥0.10 | ¥0.30 | 从 PCB 背面锁入壳内隐藏盲孔 |
| M1.7 微型螺丝 | M1.7 × 3~4 mm | 5 | ¥0.10 | ¥0.50 | 固定 1503 电机定子与转子 |
| PLA 3D 打印耳壳 | 约 6–8 g 橙色 PLA 耗材 | 1 | ¥1.00 | ¥1.00 | `Ear_Shell_V3` |
| PCB 打板均摊 | 1.6 mm FR-4 双层板（主板+编码器） | 1 | ¥5.00 | ¥5.00 | 嘉立创领券打样可 ¥0 |
| **外购与结构小计** | | | | **¥28.30** | |

### 2. 核心电子料摘要与 CSV 下载

| 采购清单 | 贴片数 | 单耳参考价 | CSV 文件（可直接导入立创商城） |
|---|---:|---:|---|
| 方案 A：分立超薄版主板（含 `ESP32-S3-MINI-1-N4R2` ¥17、`DRV8311`、`INMP441` 等） | 69 颗 | **¥45.60** | [`BOM-Discrete-Beni-E-ear.csv`](./bom/BOM-Discrete-Beni-E-ear.csv) |
| 方案 B：XIAO 集成版主板（含 `XIAO ESP32-S3 Plus`、`DRV8311`、`INMP441` 等） | 23 颗 | **¥62.60** | [`BOM-XIAO-Beni-E-ear.csv`](./bom/BOM-XIAO-Beni-E-ear.csv) |
| 通用：MT6701QT 磁编码器子板 | 3 颗 | **¥8.00** | [`BOM-Encoder-MT6701.csv`](./bom/BOM-Encoder-MT6701.csv) |
| 外购件与结构螺丝清单 | — | **¥28.30** | [`BOM-Purchased-Mechanical.csv`](./bom/BOM-Purchased-Mechanical.csv) |

- **单耳总计（估算）**：方案 A 分立版 **≈ ¥81.90 / 只**（双耳 ≈ ¥164）｜方案 B XIAO 版 **≈ ¥98.90 / 只**（双耳 ≈ ¥198）
- *注：帽子端协调主控（如额外 1 块 [XIAO ESP32-S3](https://e.tb.cn/h.jqwa8Fd4KWFviiB?tk=Kx4Z67bGNov)）两耳共用，未计入单耳成本。*

---

## 🔗 致谢与参考项目

- **核心 FOC 硬件架构参考**：[**RamBros3D Miniata**](https://rambros3d.com/hardware/miniata/) — 本项目的 `DRV8311 + MT6701 + ESP32-S3` 微型闭环无刷驱动思路深受 Miniata 启发，特此致谢！
- **社区与机器人平台**：Mondo Robotics Beni 及社区里各种天马行空的耳朵改装创意。

---

## 📂 仓库目录结构

```text
Beni-E-ear/
├── assets/               # 360° 旋转爆炸图 GIF、高清爆炸渲染图、V3 外壳预览
├── bom/                  # 完整 BOM 汇总文档与 4 份可导入 CSV
├── cad/                  # Ear_Shell_V3 STEP/STL、整机装配 STEP、分层 3D 零件
├── docs/                 # GitHub Pages 项目官网（含 Three.js 实时交互 3D 爆炸视图）
├── hardware/
│   ├── easyeda-pro/      # 嘉立创 EDA 专业版完整工程（分立版 + XIAO 版 + 编码器）
│   ├── fab/              # 已验证可直接下单的 Gerber 压缩包
│   ├── schematics/       # 三张高清原理图 PNG
│   └── pcb-renders/      # 两版 PCB 2D/3D 高清渲染图
└── README.md
```
