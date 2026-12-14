<!--
SPDX-FileCopyrightText: Copyright 2026 Beijing Xingdongjiyuan Co. Ltd.
SPDX-License-Identifier: MIT
-->

# XHAND1 Pro-U FAQ · 常见问题

[English](#english) · [中文](#中文) · [Web version / 网页版](https://roboterax.github.io/xhand1-pro-u/faq.html) · [Specifications / 规格参数](SPECS.md) · [← README](../README.md)

## English

### Product and design

<details>
<summary><b>1. What is XHAND1 Pro-U, and how does it relate to XHAND1 Pro?</b></summary>

XHAND1 Pro-U is a variant of the XHAND1 Pro series, not a new product line. It uses the same joint modules, palm board, tactile sensors and wiring harness as XHAND1 Pro. The changes are concentrated in the finger and thumb configuration, which is adapted to the DexUMI glove.

See [XHAND1 Pro-U vs XHAND1 Pro](https://roboterax.github.io/xhand1-pro-u/specs.html#compare) for the full list of differences.

</details>

<details>
<summary><b>2. Why are the fingertips linkage-driven, with five fewer joint modules? Is this a downgrade?</b></summary>

No. The change makes the hand shape closer to a human hand when demonstrations are collected with a glove. The fingertips of the four fingers are linkage-driven (underactuated), five joint modules are removed, and finger length is close to that of a human hand. This also allows smaller fingertip tactile sensors, so the glove is easier to put on.

</details>

<details>
<summary><b>3. What changed on the thumb?</b></summary>

The thumb’s position relative to the four fingers has been adjusted and one joint removed, so that wearing the DexUMI glove is more comfortable and the configuration corresponds more closely to the glove.

</details>

<details>
<summary><b>4. Why is there no tactile sensing at the centre of the palm?</b></summary>

During glove-based collection the centre of the palm deforms, so a tactile sensor fixed there would not give meaningful data. Tactile sensing is retained at the fingertips, the third (distal) phalanges and the palm.

</details>

<details>
<summary><b>5. Is there anything else special about the palm?</b></summary>

The palm has an additional lateral degree of freedom that adapts the grasp as the palm deforms.

</details>

### Specifications and performance

<details>
<summary><b>6. What are the main specifications?</b></summary>

- 16 active degrees of freedom; 20 joint axes in total, including 4 coupled joints
- Weight 0.952 kg
- Grasp diameter 14–100 mm
- Thumb length 77.1 mm, index finger length 100.6 mm
- Fingertip force 15 N (fingers pressing in a closed-fist posture)
- Supply DC 24–72 V, 48 V nominal; ≈ 0.2 A static and ≈ 240 W peak at 48 V
- Communication: EtherCAT and RS485 (CAN FD not enabled)
- Repeated open/close rate > 5 Hz
- Tactile sensing at the fingertips, third (distal) phalanges and palm
- Left- and right-hand URDF and STL models

Other parameters are listed under [Specifications](https://roboterax.github.io/xhand1-pro-u/specs.html#specs).

</details>

<details>
<summary><b>7. Are these figures guaranteed?</b></summary>

The specifications listed in the previous question are confirmed, and we commit to them. For any other specification, please contact our sales or pre-sales team to confirm: [MKT@robotera.com](mailto:MKT@robotera.com).

</details>

<details>
<summary><b>8. What are the accuracy and repeatability?</b></summary>

The repeatability design target is ± 0.1 mm (angular accuracy target 0.1°); see [Specifications](https://roboterax.github.io/xhand1-pro-u/specs.html#specs) for backlash and other values. Individual hands can differ slightly in joint-angle consistency; this can be handled on the customer’s algorithm side.

</details>

<details>
<summary><b>9. How is force control?</b></summary>

Force-control tuning is supported. Performance depends on the actual tuning, and no specific force-control metrics are committed.

</details>

### Capabilities and use

<details>
<summary><b>10. What can the hand do?</b></summary>

Its core purpose is reproducing the DexUMI data-collection solution, corresponding to NVIDIA GR00T dexterous manipulation research. We encourage customers to try other manipulation tasks, but results are not guaranteed.

</details>

<details>
<summary><b>11. Can it be deployed directly on a production line?</b></summary>

No. It is not designed for industrial deployment, and we do not recommend using it that way.

</details>

<details>
<summary><b>12. Can it pick up eggs, turn screws or fold clothes?</b></summary>

Tasks like these are in the “encouraged to try” range. We do not commit to success rates or cycle times. The SDK and URDF are provided so you can run these experiments yourself.

</details>

### Interfaces and integration

<details>
<summary><b>13. What is the mechanical interface (mounting flange, bolt pattern)? Is an adapter plate supplied?</b></summary>

All mechanical interface drawings are public:

- [Onshape CAD model](https://cad.onshape.com/documents/356d3078b9f9edebd2b4b479/w/db3bdeefa5b9535e8b2f8dcc)
- [Flange drawings](https://github.com/roboterax/xhand1pro/blob/main/documents/flange-drawings-en.md)

Download them to 3D-print or machine the parts you need.

</details>

<details>
<summary><b>14. What is the electrical interface: supply, connectors and communication bus?</b></summary>

Communication is via **RS485** and **EtherCAT**.

- **Supply:** DC 24–72 V input, 48 V nominal. Static current ≈ 0.2 A at 48 V; peak power ≈ 240 W (≈ 5 A at 48 V). These figures come from the XHAND1 Pro joint-module platform; with 16 active DoF the Pro-U peak is expected at or below this level and will be confirmed on the shipping unit.
- **Connectors** (hand side, version-1 interface with XH08-V1.2 harness): XT30 power connector; EtherCAT on GHR-04V-S (EC-RP / EC-RN / EC-TN / EC-TP); CAN FD on GHR-02V-S; RS485 on XT30U(2+2)-F (485-P / 485-N). Debug end: RJ45 plug (T568B) for EtherCAT, USB 2.0 for RS485. CAN FD is not enabled on the Pro-U configuration.
- **EtherCAT:** 1 ms PDO cycle, 4 finger joints transferred per cycle; the whole hand refreshes at 250 Hz.
- **RS485:** 8 data bits, no parity, 1 stop bit, 3 Mbps, CRC16 over the full frame, half-duplex request–response.

The final pinout follows the harness drawing shipped with each unit.

</details>

<details>
<summary><b>15. Can it be mounted on our robot arm?</b></summary>

We provide the hand, the SDK and the mechanical interface drawings (see above), which you can download to 3D-print or machine an adapter. Integration with third-party robot arms is done on the customer side; we do not undertake it. Communication is via EtherCAT and RS485.

</details>

### Software, SDK and simulation

<details>
<summary><b>16. Can our own software read raw tactile data and joint positions, and command each active joint independently? At what rates?</b></summary>

Yes. The SDK reads raw tactile data and joint positions, and commands each active joint independently. It supports C++ and Python.

- Documentation is shared with XHAND1 Pro: [XHAND1 Pro SDK manual](https://docs.cloud.robotera.com/en/manuals/XHAND-1-Pro/v1.0/)
- Over EtherCAT the whole hand refreshes at 250 Hz (1 ms PDO cycle, 4 finger joints per cycle).
- RS485 runs at 3 Mbps, half-duplex request–response.

</details>

<details>
<summary><b>17. Is ROS supported?</b></summary>

Yes. We provide the SDK, a CLI and URDF models. ROS is supported, and the bring-up sample scripts are being updated.

</details>

<details>
<summary><b>18. Is there host software or a graphical interface?</b></summary>

No. There is no host application or GUI. The software consists of the SDK, a CLI and URDF models.

</details>

<details>
<summary><b>19. Is a URDF or simulation model available?</b></summary>

Yes. Left- and right-hand URDF models with STL meshes are published in [Part 1](https://roboterax.github.io/xhand1-pro-u/index.html#urdf) of this project. [Download URDF V1.2](https://roboterax.github.io/xhand1-pro-u/downloads/XHAND1ProU_urdf_V1.2_MIT_compat.zip).

</details>

<details>
<summary><b>20. Are there guides for tactile sensing and force control?</b></summary>

Yes. A tactile-sensing guide and a force-control tuning guide are provided with delivery.

</details>

### Teleoperation and data collection

<details>
<summary><b>21. Which teleoperation or data-collection equipment do you recommend or have tested?</b></summary>

We recommend DexUMI, a UMI-style, high-efficiency data-collection system: [NVIDIA GEAR DexUMI software](https://research.nvidia.com/labs/gear/hardware-prototypes/GEAR_DexUMI/software.html#data-collection). NVIDIA’s DexUMI has joint positions, joint angles and tactile sensors identical to XHAND1 Pro-U; the two are an official pair.

See also [NVIDIA GR00T 2: DexUMI → XHAND1 Pro-U demonstrations](https://research.nvidia.com/labs/gear/gr00t-2/#dexumi).

</details>

<details>
<summary><b>22. Is a glove included? Can I collect data while wearing it?</b></summary>

The product includes a fabric glove made to fit the hand. The DexUMI data-collection system is obtained from NVIDIA’s public release and is not supplied by us; we ensure that the hand’s configuration corresponds to it.

</details>

### Package and warranty

<details>
<summary><b>23. What is needed besides the hand? Are accessories supplied?</b></summary>

The following are included free of charge:

- Power adapter
- EtherCAT and RS485 cables
- Base holder and screws

Additional parts require purchase.

</details>

<details>
<summary><b>24. What is the warranty period?</b></summary>

The official warranty is six months, as the product is intended for research use. This can be discussed.

</details>

*Answers are for evaluation reference and do not constitute a contractual offer. Specifications, configuration and acceptance criteria are governed by the signed contract and the shipping specification.*

Other questions: [MKT@robotera.com](mailto:MKT@robotera.com)

## 中文

### 产品定位与设计

<details>
<summary><b>1. 这是什么产品？和 XHAND1 Pro 是什么关系？</b></summary>

XHAND1 Pro-U 是 XHAND1 Pro 系列的一个变种，不是新开的产品线。关节模组、掌心板、触觉、线束与 XHAND1 Pro 是同一套，变化集中在手指与拇指构型，目的是适配 DexUMI 手套。

完整差异见 [XHAND1 Pro-U 与 XHAND1 Pro 构型差异](https://roboterax.github.io/xhand1-pro-u/specs.html#compare)。

</details>

<details>
<summary><b>2. 为什么四指改连杆、去掉 5 个关节模组？是不是降配？</b></summary>

不是降配，是为了戴手套采集时手型更接近人手：四指指尖改为连杆欠驱，去掉 5 个关节模组，手指长度做到接近人手。这个改动也让指尖触觉能做得更小，方便套手套。

</details>

<details>
<summary><b>3. 拇指改了什么？</b></summary>

拇指相对四指的位置做了调整，并去掉一个关节，目的是戴 DexUMI 手套时更舒适、构型更对应。

</details>

<details>
<summary><b>4. 为什么去掉手掌中心的触觉？</b></summary>

戴手套采集时手心区域本身在形变，固化在那里的触觉没有意义。指尖、第三指节（远端）和掌部的触觉保留。

</details>

<details>
<summary><b>5. 掌部还有什么特别设计？</b></summary>

掌部有一个额外的侧摆自由度，用来适应手掌形变时的抓握。

</details>

### 规格与性能

<details>
<summary><b>6. 主要规格是什么？</b></summary>

- 主动自由度 16，总关节轴数 20（含 4 个耦合关节）
- 整手重量 0.952 kg
- 抓握直径 14–100 mm
- 拇指长 77.1 mm，食指长 100.6 mm
- 指尖力 15 N（手指握拳状态下按压）
- 供电 DC 24–72 V，48 V 标称；48 V 下静态电流约 0.2 A、峰值约 240 W
- 通讯支持 EtherCAT 与 RS485（CAN FD 未启用）
- 重复开合速度大于 5 Hz
- 触觉覆盖指尖、第三指节（远端）及掌部
- 提供左右手 URDF 与 STL 模型

其他参数见 [规格参数](https://roboterax.github.io/xhand1-pro-u/specs.html#specs)。

</details>

<details>
<summary><b>7. 这些数字都能保证吗？</b></summary>

上一题列出的规格均已确认，我们可以承诺。其他规格请联系我们的销售或售前确认：[MKT@robotera.com](mailto:MKT@robotera.com)。

</details>

<details>
<summary><b>8. 精度和重复定位精度是多少？</b></summary>

重复定位精度的设计目标为 ± 0.1 mm（角度精度目标 0.1°），背隙等参数见 [规格参数](https://roboterax.github.io/xhand1-pro-u/specs.html#specs)。不同手之间存在一定的角度一致性差异，可以在客户侧算法中处理。

</details>

<details>
<summary><b>9. 力控怎么样？</b></summary>

支持力控调试，性能以实际调试为准，不作具体指标承诺。

</details>

### 能力边界

<details>
<summary><b>10. 这只手能做什么？</b></summary>

核心用途是复现 DexUMI 的数据采集方案，对应 NVIDIA GR00T 的灵巧操作研究。其他操作能力鼓励客户自己尝试，我们不保证结果。

</details>

<details>
<summary><b>11. 能直接部署到产线干活吗？</b></summary>

不能，它也不是为工业部署设计的，我们不建议这么用。

</details>

<details>
<summary><b>12. 能抓鸡蛋、拧螺丝、叠衣服吗？</b></summary>

这类属于“鼓励尝试”的范围，我们不承诺成功率、不承诺节拍；SDK 和 URDF 会提供，客户可以自己跑。

</details>

### 接口与集成

<details>
<summary><b>13. 机械接口是什么（安装法兰、螺栓孔位）？是否提供转接板？</b></summary>

机械接口图纸均已公开：

- [Onshape CAD 模型](https://cad.onshape.com/documents/356d3078b9f9edebd2b4b479/w/db3bdeefa5b9535e8b2f8dcc)
- [法兰图纸](https://github.com/roboterax/xhand1pro/blob/main/documents/flange-drawings-en.md)

可下载后 3D 打印或机加工所需零件。

</details>

<details>
<summary><b>14. 电气接口是什么：供电、连接器与通讯总线？</b></summary>

通讯接口为 **RS485** 与 **EtherCAT**。

- **供电：** DC 24–72 V 输入，48 V 标称。48 V 下静态电流约 0.2 A；峰值功率约 240 W（48 V 下约 5 A）。以上数据沿用 XHAND1 Pro 关节模组平台；Pro-U 为 16 个主动自由度，峰值预计不高于该水平，以出货实机确认为准。
- **连接器**（手端，第 1 版接口，配 XH08-V1.2 线束）：电源为 XT30；EtherCAT 为 GHR-04V-S（EC-RP / EC-RN / EC-TN / EC-TP）；CAN FD 为 GHR-02V-S；RS485 为 XT30U(2+2)-F（485-P / 485-N）。调试端：EtherCAT 为 RJ45 插头（T568B），RS485 为 USB 2.0。Pro-U 构型未启用 CAN FD。
- **EtherCAT：** PDO 周期 1 ms，每周期传输 4 个手指关节，整手刷新率 250 Hz。
- **RS485：** 8 位数据位、无校验、1 位停止位，3 Mbps，整帧 CRC16 校验，半双工请求–应答。

最终针脚定义以每台随附的线束图为准。

</details>

<details>
<summary><b>15. 能接我们的机械臂吗？</b></summary>

我们提供手本体、SDK 和机械接口图纸（见上题），客户可下载后 3D 打印或机加工转接件；与第三方机械臂的集成适配由客户侧完成，我们不承接。通讯支持 EtherCAT 和 RS485。

</details>

### 软件、SDK 与仿真

<details>
<summary><b>16. 客户自己的软件能否读取原始触觉数据和关节位置，并单独控制每个主动关节？采样率多少？</b></summary>

可以。SDK 可读取原始触觉数据与关节位置，并可对每个主动关节单独下发指令，支持 C++ 和 Python。

- 文档与 XHAND1 Pro 同一套：[XHAND1 Pro SDK 手册](https://docs.cloud.robotera.com/en/manuals/XHAND-1-Pro/v1.0/)
- EtherCAT 下整手刷新率 250 Hz（PDO 周期 1 ms，每周期 4 个手指关节）。
- RS485 为 3 Mbps 半双工请求–应答。

</details>

<details>
<summary><b>17. 支持 ROS 吗？</b></summary>

支持。我们提供 SDK、CLI 和 URDF；支持 ROS，bringup 用的 sample script 正在更新。

</details>

<details>
<summary><b>18. 有上位机吗？有图形界面吗？</b></summary>

没有上位机，也不提供图形界面。软件为 SDK、CLI 和 URDF 模型。

</details>

<details>
<summary><b>19. 有 URDF 或仿真模型吗？</b></summary>

有。左右手 URDF 与 STL 网格已在本项目 [Part 1](https://roboterax.github.io/xhand1-pro-u/index.html#urdf) 公开发布，可直接 [下载 URDF V1.2](https://roboterax.github.io/xhand1-pro-u/downloads/XHAND1ProU_urdf_V1.2_MIT_compat.zip)。

</details>

<details>
<summary><b>20. 触觉怎么用？有说明吗？</b></summary>

有。触觉使用说明和力控调试说明随产品交付提供。

</details>

### 遥操作与数据采集

<details>
<summary><b>21. 推荐或测试过哪些遥操作、数据采集设备？</b></summary>

我们推荐使用 DexUMI，一种 UMI 类型的高效数据采集系统：[NVIDIA GEAR DexUMI 软件](https://research.nvidia.com/labs/gear/hardware-prototypes/GEAR_DexUMI/software.html#data-collection)。NVIDIA DexUMI 的关节位置、关节角度以及触觉传感器与 XHAND1 Pro-U 一致，二者是官方配对。

另见 [NVIDIA GR00T 2：DexUMI → XHAND1 Pro-U 演示](https://research.nvidia.com/labs/gear/gr00t-2/#dexumi)。

</details>

<details>
<summary><b>22. 手套是配套的吗？能戴着采集吗？</b></summary>

随产品提供的是匹配佩戴用的织物手套；数采用的 DexUMI 系统按 NVIDIA 公开发布获取，不由我们供货，我们保证的是手的构型与其对应。

</details>

### 交付与保修

<details>
<summary><b>23. 除了手还需要什么？配件是否提供？</b></summary>

以下配件随产品免费提供：

- 电源适配器
- EtherCAT 与 RS485 线缆
- 底座支架与螺丝

其他额外部件需另行购买。

</details>

<details>
<summary><b>24. 保修期是多久？</b></summary>

官方保修期为半年，因为本产品面向研究用途；具体可以商量。

</details>

*以上回答仅供评估参考，不构成合同要约；具体参数、配置与验收标准以双方签署的合同及出货规格书为准。*

其他问题：[MKT@robotera.com](mailto:MKT@robotera.com)
