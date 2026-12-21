# PCB 08 · Dual-SIM

[**Download the engineering kit · 下载参考工程**](https://github.com/knitpcb/pcb-case-08/raw/refs/heads/main/PCB-08-Dual-SIM-AD.zip)

Two Altium revisions with a pad-by-pad comparison. Extract the ZIP and open **compare.html** locally. Select a designator, switch sides or click a measurement row. No network connection is required.

完整解压后，打开 **compare.html**，可离线检索位号、切换板面、点选测量数据。用 Altium Designer 打开项目时请保留目录结构。

## A second SIM and a camera bus change  
**双 SIM 相机主板，两处独立改动**

**Two independent changes** on a four-layer 4G dual-camera board. Compare the actual A and C projects. Align HOLE1 through HOLE4, then inspect the nets below.

| Pad | Revision A | Revision C |
|---|---|---|
| U12.C3 · U13.6 · U10.13 | USIM_CLK | USIM_CLK |
| U20.6 → U10.62 | U20 absent | USIM2_CLK |
| J17.12 | I2C0_SDA | I2C2_SDA |
| J17.13 | I2C0_SCL | I2C2_SCL |
| U5.A4 / A5 | I2C0_SDA / SCL | I2C0_SDA / SCL |

1. U12 and U13 share the first SIM clock. The new M2M footprint U20 uses the second clock. Follow U20.6 to U10.62 and check reset, data and supply on pins 63–65. Footprint count cannot tell you the population or supported operating modes.
2. On the bottom, J17 stayed in place. Its camera bus moved to I²C2. The onboard U5 sensor remains on I²C0. This change is a separate requirement.
3. The [case report](https://knitpcb.cn/case-dual-sim-camera.html) estimates about seven hours manually. It records two hours with Knit for placement and most routing, plus an **estimated** hour of engineering work for GND pours and Gerber export. These figures describe this revision only. They do not certify fabrication readiness.

**四层 4G 双目相机主板的两项独立改动。** 用 HOLE1 至 HOLE4 对齐 A、C 两版实际工程，再核对上表。

1. U12 和 U13 共用第一路时钟。新增的贴片 SIM 位号 U20 使用第二路时钟。沿 U20.6 查到模组 U10.62，再复查 63 至 65 脚的复位、数据和供电。不能按封装数推断实装数量或工作模式。
2. 底面 J17 保持原位，12、13 脚从 I²C0 改接 I²C2。板载相机 U5 保留 I²C0。相机分总线与增加 SIM 是两项独立需求。
3. 这次全人工约 7 小时是估算。Knit 耗时 2 小时，布局布线基本完成。GND 覆铜和 Gerber 导出仍需人工，预计另用 1 小时。数据仅适用于本例，不代表已经完成投产验证。

## Contents · 文件说明

- `01-before/` is FXG52A. `02-after/` is FXG52C. Extract the complete folders, including `02-after/reference/`. Each revision has its own PrjPcb, PcbDoc and ten SchDoc files.
- `audit/` contains positions and pad nets for both revisions plus a short list of comparison points. Blank net fields can also mean that a pad or footprint did not exist in that revision.

`01-before` 和 `02-after` 分别为原版 A、改版 C。请完整解压，保留新版的 `reference` 子目录。每版都有项目、板文件和十张原理图。`audit` 可对照两版坐标和焊盘网络。网名留空也可能表示该版没有对应焊盘或位号。



## Verify · 复核

Run `python verify.py` with Python 3.8+ next to the downloaded ZIP and its SHA256SUMS.txt, or run the copy inside the extracted kit. No additional packages are required. It checks file hashes, project document references and the supplied data exports. The viewer plots footprint origins from above. It omits tracks, pads and component bodies.

用 Python 3.8 以上版本运行 `python verify.py`，即可校验文件摘要、项目文档引用和导出表计算。对照页始终以顶面俯视显示原点。焊盘、实体、布线、装配和设计规则请在工程里另行复核。

Source materials retain their original notices and terms. Machine-local paths and unavailable project links have been cleaned where applicable. External libraries, templates and output jobs may be absent. Review a working copy before making changes or manufacturing.

原始资料保留原有权利声明和使用条款。公开副本整理了本机路径和无效工程引用，可能不含外部库、模板或输出任务。请在副本上操作，投产前由工程师复核。

[Knit](https://knitpcb.com)
