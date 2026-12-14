<!--
SPDX-FileCopyrightText: Copyright 2026 Beijing Xingdongjiyuan Co. Ltd.
SPDX-License-Identifier: MIT
-->

# XHAND1 Pro-U Specifications · 产品规格

[English](#english) · [中文](#中文) · [Web version / 网页版](https://roboterax.github.io/xhand1-pro-u/specs.html) · [FAQ / 常见问题](FAQ.md) · [← README](../README.md)

## English

*External release V1.0 · Comparison with XHAND1 Pro · December 2026*

### Overview

| Item | Details |
| --- | --- |
| Product | XHAND1 Pro-U |
| Positioning | A derivative configuration of the XHAND1 Pro series for embodied-AI data collection and algorithm research. Core components (joint modules, palm board, tactile sensors and wiring harness) are shared with XHAND1 Pro; finger length, fingertip actuation, thumb position and tactile layout are adapted for glove-based data collection. |
| DexUMI integration | Adapted to the NVIDIA DexUMI data-collection glove, supporting closed-loop validation from glove data collection to model training and deployment on the hand. |
| Intended users | · Embodied-AI and robotics research teams at leading technology companies<br>· Robotics and embodied-AI laboratories at universities and research institutes<br>· Embodied-AI research groups in industrial companies |
| Applications | · Primary: reproducing and validating the DexUMI data-collection and deployment pipeline<br>· Extended: the feasibility of other manipulation tasks is to be validated by the user against this configuration’s degrees of freedom and performance limits |
| Scope of use | For research and model development. Not intended as long-term production-line equipment; no industrial-grade continuous-duty lifetime is guaranteed, and the product has not been certified to volume-deployment standards. |
| In the box | Hand, travel-case insert and protective carrying case (dimensions under Specifications). Includes a black fabric glove with openings at the tactile sensor locations; custom logo printing is available on request. |
| DexUMI glove | The DexUMI glove solution is under development by RobotEra and is not currently sold separately. Please contact us to discuss a technical solution for use with the hand. |

### Specifications

| Category | Item | Value | Notes |
| --- | --- | --- | --- |
| **Basic** | Weight | 0.952 kg | Heavier than XHAND1 Pro due to added structural parts; final value subject to measurement of the complete hand |
|  | Dimensions (L × W × H) | 216 × 100 × 66 mm | Fingers shortened to near human-hand size |
|  | Active degrees of freedom | 16 | Joint modules carried over from XHAND1 Pro; fingertips are linkage-driven (underactuated) |
|  | Total joints | 20 | Includes linkage-driven joints; thumb has 2 phalanges, the other four fingers 3 each |
|  | Finger length | Thumb 77.1 mm; index finger 100.6 mm | From the MCP flexion joint to the fingertip, fingers straight (URDF) |
|  | Phalanx length (index finger) | Distal ≈ 44.6 mm; middle ≈ 22 mm; proximal 34.5 mm | Joint axis to joint axis (distal: to fingertip), from the URDF; sized to fit inside the data-collection glove |
| **Motion performance** | Minimum grasp diameter | 14 mm | Same as XHAND1 Pro |
|  | Maximum grasp diameter | 100 mm | Measured; reduced from 160 mm on XHAND1 Pro |
|  | Fingertip force | 15 N | Fingers pressing in a closed-fist posture |
|  | Repeated open/close rate | > 5 Hz | — |
|  | Repeatability | ± 0.1 mm | Angular accuracy target 0.1° |
|  | Joint backlash | < ± 0.25 mm (excluding linkage joints)<br>< ± 0.3 mm (linkage joints) | As-shipped values; linkage joints are purely structural and have slightly higher backlash |
| **Control** | Control modes | MIT mode / position mode | Motor and joint drive carried over from XHAND1 Pro |
| **Sensing** | Tactile coverage | Fingertips (including nails), third (distal) phalanges, palm | Compared with XHAND1 Pro, second-phalanx sensing and one palm-centre sensor are removed |
|  | Tactile type | 3D force sensing | XHAND1 Pro tactile architecture, with sensor positions re-arranged for this configuration |
| **Electrical** | Supply voltage | DC 24 V – 72 V | — |
|  | Communication | EtherCAT / RS485 | CAN FD is not offered on this configuration |
| **Reliability** | Service life | > 200,000 cycles (tested under load) | Joint modules and wiring harness follow XHAND1 Pro shipping standards |
| **Environment** | Operating temperature | 10 – 40 °C | Indoor, room-temperature use |
|  | Storage temperature | 0 – 40 °C | — |
|  | Operating and storage humidity | < 60% RH | — |
|  | Ingress protection | IP20 | Subject to the complete-unit test report |
| **Accessories & packaging** | Travel-case insert | 258 × 250 × 90 mm | Outer dimensions; fits in a laptop bag or backpack |
|  | Carrying case | Outer 517 × 430 × 206 mm<br>Inner 483 × 363 × 195 mm | Plastic protective case; approx. 4.7 kg packed |
|  | Fabric glove | Black, with openings at tactile sensor locations | For vision-based algorithm experiments; custom logo printing available on request |
| **Certification & quality** | Certification & safety | Configured for research and development use | Overseas certification and safety certification to volume-deployment standards have not been completed |
|  | Complete-unit testing | Covers DoF, tactile, joint and communication tests | XHAND1 Pro test items plus items specific to this configuration |

> The specifications listed in FAQ question 6 are confirmed. Other parameters are governed by the shipping specification; please confirm them with our sales or pre-sales team.

### XHAND1 Pro-U vs XHAND1 Pro

| Item | XHAND1 Pro | XHAND1 Pro-U | Impact |
| --- | --- | --- | --- |
| Fingertip actuation | Fully active fingertips | **Linkage-driven (underactuated)** | Fingertips move as coupled joints and are no longer independently controllable |
| Active DoF | 21 | **16** (**−5**) | Five fingertip joint modules removed |
| Finger length | Standard | **Shortened to near human-hand size** | Fits inside the data-collection glove |
| Thumb position | Standard | **Moved ≥ 5 mm towards the back of the hand and ≥ 5 mm along the finger-extension direction** (**≥ 5 mm**) | Better fit and comfort when the glove is worn |
| Little-finger position | Standard | **Lowered** | Configuration closer to the human hand |
| Phalanges | 3 on all five fingers | **Thumb 2; other four fingers 3** | 20 joints in total |
| Tactile coverage | Full hand (fingertips, finger pads, palm) | **Fingertips (incl. nails), third (distal) phalanges, palm** | Second-phalanx sensing and one palm-centre sensor removed |
| Maximum grasp diameter | 160 mm | **100 mm** (**−60 mm**) | Narrower grasp range for large objects |
| Communication | EtherCAT / RS485 / CAN FD | **EtherCAT / RS485** (**−CAN FD**) | CAN FD is not offered on this configuration |
| Weight | 0.884 kg | **0.952 kg** (**+68 g**) | Slightly heavier after structural changes |
| Positioning | General-purpose dexterous manipulation platform | **Data collection and algorithm research; not for deployment** | Different application scenarios and acceptance criteria |

> Only the main configuration differences from XHAND1 Pro are listed; for anything else, refer to Specifications.

### Usage limits and safety

1. **Use scenarios.** For research and development: data collection, algorithm validation and solution reproduction. Not for production-line deployment, long-term continuous operation or human-robot collaborative production.
2. **Performance limits.** Fingertips are linkage-driven, so fingertip force and end-point accuracy in some postures differ from XHAND1 Pro. The feasibility of other manipulation tasks must be validated by the user against the configuration and specifications.
3. **Grip force and protection.** The hand has over-current, over-temperature and overload protection. Grip force is limited; do not use it to grip people, fragile items or objects beyond the rated load.
4. **Safety warning.** The fingers present a pinch hazard when powered. Keep hands clear of the range of motion during commissioning and operation, and configure the emergency stop and limits according to the supplied instructions.
5. **Certification scope.** This product has not obtained overseas certification or safety certification to volume-deployment standards. Confirm compliance requirements before use in a specific region or scenario.
6. **Reliability figures.** Service life and backlash are as-shipped test values; they change with use and do not constitute a long-term duty commitment.
7. **Data and compliance.** When training models on collected data, users are responsible for the data source, scope of use and applicable compliance requirements.
8. **Versions and changes.** This is an external communication version; the shipping specification prevails. Specifications are subject to change without notice.

*This page is for evaluation reference only and does not constitute a contractual offer. Specific parameters, configuration and acceptance criteria are governed by the signed contract and the shipping specification.*

## 中文

*对外沟通版本 V1.0 ｜ 与 XHAND1 Pro 对比版 ｜ 2026 年 12 月*

### 产品概述

| 项目 | 内容 |
| --- | --- |
| 产品名称 | XHAND1 Pro-U |
| 产品定位 | XHAND1 Pro 系列的衍生构型，面向具身智能数据采集与算法研究。核心部件（关节模组、掌心板、触觉、线束）与 XHAND1 Pro 保持一致，并针对手套采集场景对指长、指尖驱动方式、拇指位置与触觉布置做了适配性调整。 |
| 与 DexUMI 的协同 | 已完成与 NVIDIA DexUMI 数据采集手套的适配，可支持「手套采集数据—模型训练—灵巧手部署」的闭环验证。 |
| 目标客户 | · 头部科技公司具身智能与机器人研究团队<br>· 高校与科研院所的机器人与具身智能实验室<br>· 工业企业的具身智能研究部门 |
| 主要应用 | · 主要用途：复现并验证 DexUMI 数据采集与部署方案<br>· 扩展用途：其他操作任务的可行性，由客户结合本构型自由度与性能边界自行验证 |
| 使用边界 | 面向研究与模型开发场景，不作为产线长期作业设备；不承诺工业级连续作业寿命，亦未按量产部署标准完成认证。 |
| 配套与交付 | 整手 + 旅行套装内衬 + 防护包装箱（尺寸见「规格参数」）；随附黑色织物手套，触觉传感器位置开窗，可支持按客户需求印制标识。 |
| 配套手套说明 | DexUMI 手套方案由我司在研，当前不单独对外销售；如需配合使用，可另行沟通技术方案。 |

### 规格参数

| 类别 | 规格项 | 参数 | 说明 |
| --- | --- | --- | --- |
| **基本参数** | 重量 | 0.952 kg | 结构件相较 XHAND1 Pro 有增加，最终以整机实测为准 |
|  | 尺寸（长 × 宽 × 高） | 216 × 100 × 66 mm | 手指缩短至接近人手尺寸 |
|  | 主动自由度 | 16 | 关节模组沿用 XHAND1 Pro；指尖为连杆欠驱 |
|  | 关节总数 | 20 | 含连杆欠驱关节；拇指 2 指节、其余四指各 3 指节 |
|  | 手指长度 | 拇指 77.1 mm；食指 100.6 mm | 手指伸直时自掌指屈曲关节至指尖（依据 URDF） |
|  | 指节尺寸（食指） | 远端约 44.6 mm；中节约 22 mm；近端 34.5 mm | 按 URDF 关节轴间距计（远端为关节轴至指尖）；适配数据采集手套的佩戴空间 |
| **运动性能** | 最小抓握直径 | 14 mm | 与 XHAND1 Pro 一致 |
|  | 最大抓握直径 | 100 mm | 实测可达；相较 XHAND1 Pro（160 mm）减小 |
|  | 指尖力 | 15 N | 手指握拳状态下按压 |
|  | 重复开合速度 | > 5 Hz | — |
|  | 重复定位精度 | ± 0.1 mm | 角度精度目标 0.1° |
|  | 单关节背隙 | < ± 0.25 mm（连杆关节除外）<br>< ± 0.3 mm（连杆关节） | 为出厂状态数值；连杆关节为纯结构件，背隙略大 |
| **控制** | 控制模式 | MIT 模式 / 位控模式 | 电机与关节驱动沿用 XHAND1 Pro 方案 |
| **传感系统** | 触觉覆盖 | 指尖（含指甲）、第三指节（远端）、手掌 | 相较 XHAND1 Pro 取消第二指节与掌心中心 1 块触觉 |
|  | 触觉类型 | 三维力感知 | 沿用 XHAND1 Pro 触觉架构，点位按整手构型重新布置 |
| **电气特性** | 供电电压 | DC 24 V ~ 72 V | — |
|  | 通讯接口 | EtherCAT / RS485 | 本构型不提供 CANFD |
| **可靠性** | 使用寿命 | > 20 万次（带负载测试） | 关节模组与线束按 XHAND1 Pro 出货标准执行 |
| **环境适应性** | 工作温度 | 10 ~ 40 ℃ | 常温室内使用 |
|  | 储存温度 | 0 ~ 40 ℃ | — |
|  | 工作及储存湿度 | < 60% RH | — |
|  | 防护等级 | IP20 | 以整机测试报告为准 |
| **配件与包装** | 旅行套装内衬 | 258 × 250 × 90 mm | 外轮廓尺寸，可放入电脑包或背包 |
|  | 包装箱 | 外 517 × 430 × 206 mm<br>内 483 × 363 × 195 mm | 塑料防护箱，整箱约 4.7 kg |
|  | 织物手套 | 纯黑，触觉传感器位置开窗 | 用于视觉类算法实验，支持按客户需求印制标识 |
| **认证与质量** | 认证与安规 | 按研究与开发用途配置 | 未按量产部署标准完成海外认证与安规认证 |
|  | 整机测试 | 覆盖自由度、触觉、关节、通讯等整机测试项 | 在 XHAND1 Pro 测试项基础上补充本构型相关项目 |

> FAQ 第 6 题所列规格已确认；其他参数以出货规格书为准，请联系销售或售前确认。

### XHAND1 Pro-U 与 XHAND1 Pro 构型差异

| 差异点 | XHAND1 Pro | XHAND1 Pro-U | 对使用的影响 |
| --- | --- | --- | --- |
| 指尖驱动 | 指尖全主动 | **指尖改为连杆欠驱** | 指尖为耦合运动，不再单独可控 |
| 主动自由度 | 21 | **16** (**−5**) | 去掉 5 个指尖关节模组 |
| 手指长度 | 标准指长 | **缩短至接近人手尺寸** | 可穿戴进入数据采集手套 |
| 拇指位置 | 标准位置 | **向手背方向、四指伸直方向各移动 ≥ 5 mm** (**≥ 5 mm**) | 佩戴手套时的贴合度与舒适度提升 |
| 小拇指位置 | 标准位置 | **向下调整** | 构型更接近人手 |
| 指节数量 | 五指均为 3 指节 | **拇指 2 指节，其余四指 3 指节** | 关节总数 20 |
| 触觉覆盖 | 全掌触觉（指尖、指腹、手掌） | **指尖（含指甲）、第三指节（远端）、手掌** | 取消第二指节与掌心中心 1 块 |
| 最大抓握直径 | 160 mm | **100 mm** (**−60 mm**) | 大尺寸物体的抓取范围收窄 |
| 通讯接口 | EtherCAT / RS485 / CANFD | **EtherCAT / RS485** (**−CAN FD**) | 本构型不提供 CANFD |
| 重量 | 0.884 kg | **0.952 kg** (**+68 g**) | 结构件调整后略有增加 |
| 使用定位 | 通用灵巧操作平台 | **数据采集与算法研究，非部署作业** | 应用场景与验收口径不同 |

> 本页仅列示与 XHAND1 Pro 的主要构型差异，未列项目以「规格参数」为准。

### 使用限制与安全说明

1. **使用场景**：本产品面向研究与开发场景，用于数据采集、算法验证与方案复现；不用于产线部署、长期连续作业或人机协作生产。
2. **性能边界**：指尖为连杆欠驱，部分姿态下的指尖力与末端精度与 XHAND1 Pro 存在差异；其他操作任务的可行性需由客户结合构型与参数自行验证。
3. **夹持力与保护**：整机具备过流、过温、过载保护；夹持力存在上限，不得用于夹持人体、易碎品或超出额定负载的物体。
4. **安全警示**：通电运行时手指存在夹伤风险。调试与运行期间请保持手部远离运动范围，并按随附说明完成急停与限位设置。
5. **认证范围**：本产品未按量产部署标准取得海外认证与安规认证；如需在特定地区或场景使用，请提前确认合规要求。
6. **可靠性口径**：使用寿命与背隙为出厂状态下的测试值，会随使用时长变化，不构成长期作业承诺。
7. **数据与合规**：客户使用采集数据训练模型时，应自行确保数据来源、使用范围及相关合规要求。
8. **版本与变更**：本文件为对外沟通版本，参数以最终出货规格书为准；产品规格如有变更，不另行通知。

*本页内容仅供客户评估参考，不构成合同要约；具体参数、配置与验收标准以双方签署的合同及出货规格书为准。*
