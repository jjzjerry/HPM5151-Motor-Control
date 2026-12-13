![HPM5151 GaN 电机主控板，Rev C-GH](docs/cover.png)

# HPM5151 GaN 电机主控板

[交互引脚图](https://jjzjerry.github.io/HPM5151-Motor-Control/) · [原理图 PDF](docs/HPM5151_Schematic.pdf) · [KiCad 工程](hardware/GaN_HPM5151.kicad_pro) · [PCB 布局](hardware/GaN_HPM5151.kicad_pcb) · [物料表](hardware/BOM_布局评审.csv)

这块 80 × 40 mm 的四层主控板为 24 V GaN 电机驱动系统设计。HPM5151IN81 负责采集 16 路模拟信号、读取两组 SPI 编码器，并输出三组互补 PWM。板边的 GH 接口把采样信号和 PWM 引到外侧，方便调试时逐路核对。

> **Rev C-GH 处于布局评审阶段。** 还有 437 个连接待布线，尚未打样或实测。当前工程不能直接用于制板。此仓库仅包含主控板，不含功率底板或固件。

## 从一个信号开始

打开[交互引脚图](https://jjzjerry.github.io/HPM5151-Motor-Control/)，搜索 `SPI1_MOSI`。选择 `J2.5` 可定位编码器接口的第 5 脚，选择 `U1.1` 可定位主控的 PA13。两处使用同一个网络名，图中标记的是焊盘设计位置。离线使用时，下载并解压仓库，双击 [docs/index.html](docs/index.html)。

![主控板正面，USB-C 位于左侧](docs/HPM5151_Top.png)

| 从正面看 | 接口顺序 |
| --- | --- |
| 上边，从左到右 | J2 编码器 1、J4 JTAG、J9 高侧电流、J10 相电压、J11 PWM 观察 |
| 下边，从左到右 | J3 编码器 2、J15 温度、J14 低侧电流、J16 母线与中性点、J7 I²C 与状态 |
| 左边，从上到下 | J5 UART0、J1 USB-C、J8 UART3 |
| 右边，从上到下 | J6 CAN、J12 禁止与复位、J13 CAN |

J5 和 J8 的 1 脚方向相反。J6 和 J13 共用一条 CAN 总线。J2 至 J16 使用 JST GH 1.25 mm 系列，针数相同的接口也要按位号核对线序。

[接口与测试点](hardware/J1_J16_接口与测试点.csv) · [U1 引脚分配](hardware/U1_引脚分配.csv) · [背面排母](docs/HPM5151_Bottom.png) · [斜视图](docs/HPM5151_Angle.png)

## 打开设计

用 KiCad 10.0.4 打开 `hardware/GaN_HPM5151.kicad_pro`，保留同目录下的符号库、封装库和模型目录。原理图从 [GaN_HPM5151.kicad_sch](hardware/GaN_HPM5151.kicad_sch) 进入。

| 图纸 | 内容 |
| --- | --- |
| 01 | 电源切换、USB-C 与 CAN |
| [02](hardware/02_Controller.kicad_sch) | MCU、时钟与调试 |
| [03](hardware/03_Baseboard.kicad_sch) | 主控侧 H1/H2 接口与反馈采样 |
| [04](hardware/04_PWM.kicad_sch) | PWM 缓冲与使能 |

## 评审记录

2026 年 12 月 13 日使用 KiCad 10.0.4 复核了公开版本。工程共 152 个封装、109 个有效网络。ERC 报告为 0，原理图与 PCB 一致性差异为 0。按工程当前规则运行 DRC，除 437 个未连接项外没有其他违规。详见[检查摘要](hardware/Checks.json)。

布线前还需确认板间连接器的插合高度、电源预算及采样回流路径。完成走线、过孔和铺铜后，需要重新检查。BOM 用于布局评审，部分物料的订货型号尚未确定。

封装和三维模型的来源、许可及简化说明见 [Library notes](hardware/LIBRARY_NOTES.md)。
