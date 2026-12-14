<!--
SPDX-FileCopyrightText: Copyright 2026 Beijing Xingdongjiyuan Co. Ltd.
SPDX-License-Identifier: MIT
-->

# DexUMI Solution Partner - XHAND1 Pro-U

## DexUMI Solution Initiative

RobotEra is developing a scalable DexUMI solution for dexterous manipulation research, covering data collection, policy training and deployment on robot hands.

> **We will share the solution and supporting resources in stages.** Part 1 introduces XHAND1 Pro-U, including the hand’s design, key specifications and complete left- and right-hand URDF models. Further solution resources and integration guides are coming soon.

Explore the open-source tools and research behind the DexUMI workflow.

1. **Collect demonstrations.** [NVIDIA GEAR DexUMI software guide](https://research.nvidia.com/labs/gear/hardware-prototypes/GEAR_DexUMI/software.html) · [Source code](https://github.com/NVlabs/GR00T-DataHardwarePrototypes/tree/main/UMIverse_software/dexumi/data_collection_scripts). Calibration, recording, alignment and export of training datasets.
2. **Train policies.** [DexUMI policy training](https://github.com/real-stanford/DexUMI#%E2%80%8D%EF%B8%8F-policy-training) · [Isaac GR00T fine-tuning](https://github.com/NVIDIA/Isaac-GR00T/blob/main/getting_started/finetune_new_embodiment.md). References for the original DexUMI Diffusion Policy and NVIDIA GR00T N1.7.
3. **Deploy to the hand.** [DexUMI deployment guide](https://dex-umi.github.io/tutorial/deployment.html) · [Upstream XHand policy example](https://github.com/real-stanford/DexUMI/blob/main/real_script/eval_policy/eval_xhand.py). XHand reference implementation; the XHAND1 Pro-U integration guide is coming soon.

[NVIDIA GR00T 2: DexUMI → XHAND1 Pro-U demonstrations](https://research.nvidia.com/labs/gear/gr00t-2/#dexumi) shows policies learned from DexUMI demonstrations running on a Tianji robot with XHAND1 Pro-U hands.

**Make breakfast**

<a href="docs/assets/videos/dexumi_breakfast_robot.mp4"><img src="docs/assets/videos/dexumi_breakfast_robot.png" alt="Watch Make breakfast" width="480"></a>

**Strike a match**

<a href="docs/assets/videos/dexumi_strike_robot.mp4"><img src="docs/assets/videos/dexumi_strike_robot.png" alt="Watch Strike a match" width="480"></a>

Videos: [NVIDIA GR00T 2 research](https://research.nvidia.com/labs/gear/gr00t-2/#dexumi).

> The training and deployment links cover the original DexUMI/XHand stack and GR00T N1.7. NVIDIA’s GR00T 2 research page currently announces code availability in December 2026.

## Part 1 - XHAND1 Pro-U

XHAND1 Pro-U is a five-finger dexterous hand by RobotEra, derived from the XHAND1 Pro platform and designed for DexUMI-based demonstration collection and policy deployment research.

[Project page](https://roboterax.github.io/xhand1-pro-u/) · [Full specifications 规格参数](https://roboterax.github.io/xhand1-pro-u/specs.html) · [FAQ 常见问题](https://roboterax.github.io/xhand1-pro-u/faq.html) · [Download URDF V1.2](docs/downloads/XHAND1ProU_urdf_V1.2_MIT_compat.zip) · [MIT License](LICENSE)

<img src="docs/assets/hand-back-readme.webp" alt="XHAND1 Pro-U product render — back view" width="320">

### Design philosophy

**Glove-driven mechanical design.** The joint configuration and tactile layout are adapted around the motion-capture requirements of the DexUMI glove.

- **Linkage-driven fingertips.** The four non-thumb fingers use distal linkages to make the coupled fingertip structure more compact.
- **Reconfigured thumb.** The thumb position and joint configuration are adjusted to better match glove-captured thumb motion.
- **Key tactile regions.** Tactile sensing is retained at the fingertips and key palm regions, avoiding the central palm area that deforms during grasping.
- **Active lateral palm motion.** An active lateral degree of freedom at the outer palm adjusts the palm posture during grasping.

### Specifications

| Item | Value | Notes |
| --- | --- | --- |
| Active degrees of freedom | 16 | XHAND1 Pro: 21; fingertips are linkage-driven |
| Total joints | 20 | Includes 4 coupled joints; thumb 2 phalanges, other fingers 3 |
| Weight | 0.952 kg | Final value subject to measurement |
| Dimensions (L × W × H) | 216 × 100 × 66 mm | Fingers shortened to near human-hand size |
| Grasp diameter | 14 – 100 mm | XHAND1 Pro maximum: 160 mm |
| Fingertip force | 15 N | Fingers pressing in a closed-fist posture |
| Tactile sensing | 3D force; fingertips (incl. nails), third (distal) phalanges, palm | Second-phalanx and palm-centre sensors removed |
| Communication | EtherCAT / RS485 | CAN FD not offered |
| Supply voltage | DC 24 – 72 V | — |

The 20 joints comprise 16 actuated joints and 4 coupled distal finger joints. The coupled joints are not independently actuated.

**[Full specifications and comparison with XHAND1 Pro →](https://roboterax.github.io/xhand1-pro-u/specs.html)** Bilingual (English / 中文), also available as [Markdown](docs/SPECS.md): motion performance, electrical, environment, packaging, configuration differences, and usage limits and safety.

The specifications listed in [FAQ question 6](https://roboterax.github.io/xhand1-pro-u/faq.html#main-specs) are confirmed. Other parameters are governed by the shipping specification; please confirm them with our sales or pre-sales team.

### FAQ

Answers to the questions customers ask most often (mechanical and electrical interfaces, SDK and sampling rates, ROS and simulation, data collection, package and warranty), in English and Chinese: **[FAQ 常见问题 →](https://roboterax.github.io/xhand1-pro-u/faq.html)** · [Markdown](docs/FAQ.md)

### URDF models

The V1.2 package includes both hands, all matching STL geometry and ROS 1 description-package files.

Compatibility update: trailing whitespace in the two mid_pip mass fields has been removed. Numeric mass values, joint parameters and mesh geometry are unchanged. See [compatibility notes](docs/COMPATIBILITY.md).

| Model | URDF | Geometry |
| --- | --- | --- |
| Left hand | [xhand_left.urdf](xhand_left/urdf/xhand_left.urdf) | [50 STL meshes](xhand_left/meshes/) |
| Right hand | [xhand_right.urdf](xhand_right/urdf/xhand_right.urdf) | [50 STL meshes](xhand_right/meshes/) |

[Download the complete URDF package](docs/downloads/XHAND1ProU_urdf_V1.2_MIT_compat.zip). Keep the URDF and matching meshes together to preserve resource paths.

<details>
<summary>Model notes and loading</summary>

Each URDF contains 50 links and 49 joints (20 revolute and 29 fixed). The companion kinematics configuration identifies 16 actuated joints and 4 coupled distal finger joints. The four coupling constraints are not encoded in the standalone URDF.

Place `xhand_left` and `xhand_right` in a ROS 1 catkin workspace’s source directory, build, and source the workspace so that `package://` mesh paths resolve.

The supplied launch files have [known configuration issues](docs/KNOWN_ISSUES.md). ROS/Gazebo and NVIDIA simulator runtime compatibility has not been validated for this release.

</details>

### License

The URDF models, STL meshes, CAD export metadata and accompanying ROS package files are distributed under the MIT License. Preserve the copyright and permission notice when redistributing the assets.

**Copyright 2026 Beijing Xingdongjiyuan Co. Ltd.**

See [LICENSE](LICENSE) and [third-party notices](THIRD_PARTY_NOTICES.md). Existing SPDX annotations and asset-side `.license` files are retained. Product renders and third-party demonstration videos are outside the model license.

### Contact

**General inquiries:** [MKT@robotera.com](mailto:MKT@robotera.com)

For research ideas and discussion, please contact [research@robotera.com](mailto:research@robotera.com).

### About

[RobotEra on GitHub](https://github.com/roboterax) · [RobotEra website](https://www.robotera.com/)
