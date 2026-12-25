# Open-source 6G projects

A curated index of open-source software, datasets, testbeds, and reproducible
research for 6G. This is the 6G companion to the
[100 open-source 5G projects](https://github.com/ramrattle/100-opensource-5G-projects)
list.

**Last reviewed:** 19 December 2026

> [!NOTE]
> 6G is still a research field rather than a deployed standard. Inclusion here
> means that a project explicitly targets 6G research; it does not imply 3GPP
> compliance, production readiness, or endorsement.

## What's new

### December 2026

- Added NVIDIA Aerial ISAC SDK, Propagon, Channels4World, the OCUDU dApp
  Platform preview, and NIST 5G/6G Testbed Automation Tools.
- Added SiGMA and the DFKI UAV-to-Ground CSI dataset to **Under review**: both
  have public artifacts, but license/access terms could not be confirmed.
- Updated ETSI OpenOP for Release 2, ns3-ntn-toolkit to v3.0.1, OpenNTN to
  2.2.0, and Sionna to v2.2.1.

### November 2026

- Added WiWorld-RealData, BUPT's real-world multimodal dataset for 6G wireless
  world models (dual-band channel impulse responses with camera, LiDAR, radar,
  and GNSS data).
- Added the Wireless World Model (WWM) and Great-MCD to **Under review**: both
  have public papers, but their code and data have not been released yet.

### October 2026

- Updated OCUDU for its second release, OCUDU 26.10 (8 October 2026), which
  adds 3GPP Release 17 NTN support, 8T8R MIMO, multi-beam operation, O-RAN
  split 7.2b, and native 5G positioning.
- Added OpenNTN, the University of Bremen's 3GPP TR 38.811 non-terrestrial
  channel models for Sionna, now at version 2 on Sionna 2.x and PyTorch.
- Added the 6G-LEADER Cross-Layer Dataset (6GL-CLD26_v2), with synchronized UAV
  telemetry, O-RAN RAN metrics, and QoE measurements from 23 flight missions.

### September 2026

- Added DeepSense 6G, the large real-world multimodal sensing-and-communication
  dataset (camera, radar, LiDAR, GPS, and mmWave beams across 40+ scenarios).
- Added NIST 5GNRad, a public-domain ISAC link-level simulator aligned with
  3GPP Release 19 sensing channel models.
- Added Tiny-Twin, a CPU-only, full-stack OpenAirInterface-based digital twin
  for NextG cellular networks presented at IEEE DySPAN 2026.
- Added an **Under review** list for promising projects that are not yet
  listed because their code or license terms are unclear.
- Added the DETERMINISTIC6G 6GDetCom Simulator, an OMNeT++/INET framework for
  end-to-end deterministic (5G/6G-TSN) communication research.
- Added ns3-ntn-toolkit, an ns-3 platform for 6G non-terrestrial networks
  combining LEO constellations, NR-NTN, O-RAN control loops, THz, and RL agents.
- Updated OCUDU with its published code (GitHub mirror of the GitLab project) and
  BSD-3-Clause licensing; GNU Radio joined the OCUDU Ecosystem Foundation as a
  technical project in September 2026.
- Updated DeepMIMO to reflect DeepMIMOv4 (ray-tracing toolchain and database)
  and Sionna to reflect the 2.x release line.

### Earlier in 2026

- Added NIST ORCHAV for scenario-driven Sionna RT orchestration, reusable
  propagation frames, analysis, and interactive visualization.
- Added the 5G-MAG 6G AI Traffic Characterization Testbed for reproducible
  AI/LLM traffic experiments under emulated 5G, 6G, Wi-Fi, and satellite conditions.
- Added the ETSI OpenOP Release 1 operator-platform project.
- Added the DeepVerse 6G and BUPTCMCC-6G-DataAI+ multimodal/channel datasets.
- Added NVIDIA's Aerial Omniverse Digital Twin and the 6G-SANDBOX testbed
  ecosystem.
- Added VOTA, a reproducible framework for parallel virtualized OTA experiments.

## Platforms and testbeds

| Project | Focus | Resources |
| --- | --- | --- |
| **5G-MAG 6G AI Traffic Characterization Testbed** | Reproducible AI/LLM service-traffic experiments with network emulation, packet capture, and 60+ application/network metrics; developed to support 3GPP SA4 6G media-study contributions. | [Code](https://github.com/5G-MAG/6G-Testbed) · [License](https://github.com/5G-MAG/6G-Testbed/blob/main/LICENSE.md) |
| **ETSI OpenOP** | Operator platform for telco-cloud federation and 6G experimentation. Release 1 was announced on 18 March 2026; code is Apache-licensed. Release 2 adds Keycloak security, a Data Lab module, expanded CAMARA APIs, end-to-end operator federation, and a revamped Portal/AI² agent. | [Project](https://oop.etsi.org/) · [Release 1](https://oop.etsi.org/news/release-1/) · [License](https://oop.etsi.org/legal/code-license/) · [Release 2](https://www.etsi.org/newsroom/news/openop-release-2/) |
| **6G-SANDBOX** | European experimentation platform for validating 6G technology across distributed testbeds. | [Project](https://6g-sandbox.eu/) · [GitHub organization](https://github.com/6G-SANDBOX) |
| **OpenAirTwin** | Open-source digital twin for experimenting with wireless systems. | [Code](https://github.com/HKUOpenSource/OpenAirTwin) |
| **6G Testbeds directory** | Community-maintained directory of 6G experimental facilities. | [Code/site](https://github.com/6G-RF/6G-Testbeds.github.io) |
| **OCUDU** | Linux Foundation–hosted, permissively licensed CU/DU with a full L1/L2/L3 stack for 5G and beyond, originally seeded by the U.S. DoD FutureG office. Releases follow a six-month cadence; OCUDU 26.10 (October 2026) adds Release 17 NTN, 8T8R MIMO, multi-beam operation, and split 7.2b. GNU Radio joined the ecosystem foundation in September 2026. | [Project](https://ocudu.org/) · [Code](https://gitlab.com/ocudu/ocudu) · [GitHub mirror](https://github.com/ocudu/ocudu) · [Docs](https://github.com/ocudu/ocudu_docs) |
| **OCUDU dApp Platform** | Open dApp framework and SDK from the OCUDU AI-RAN working group for real-time AI/sensing applications in the RAN, with 23 reference packages including neural receivers and ISAC. BSD-3-Clause-Clear; public preview. | [Code](https://gitlab.com/ocudu/work_groups/wg2_ai_ran/) |
| **NIST 5G/6G Testbed Automation Tools** | Automation tooling for open-source 5G/6G testbeds, including disaggregated OCUDU deployments and interoperable OCUDU/Duranta/OSC setups (v1.81, December 2026). NIST software terms. | [Code](https://github.com/usnistgov/O-RAN-Testbed-Automation) |
| **openran-6g** | Zero-dependency Python 6G Open RAN (O-RAN WG1–WG11 / 3GPP Rel-20 / AI-RAN) reference stack: Near-RT RIC with 6 xApps (Traffic Steering, HRLLC Slice SLA, ISAC Sensing, Mobility Handover, Energy Sleep, WG11 RF Anomaly), SMO/Non-RT RIC (A1/O1/O2), E2AP v3.0 wire codec, SQLite RNIB, and deterministic 7-gate RIC benchmark. MIT. | [Code](https://github.com/nbajpai-code/6g) · [Releases](https://github.com/nbajpai-code/6g/releases) · [License](https://github.com/nbajpai-code/6g/blob/master/LICENSE) |

## Datasets and channel models

| Project | Focus | Resources |
| --- | --- | --- |
| **DeepSense 6G** | Large-scale real-world dataset of synchronized camera, radar, LiDAR, GPS, and mmWave beam measurements across 40+ V2I, V2V, drone, RIS, and indoor scenarios. | [Dataset](https://www.deepsense6g.net/) · [IEEE DataPort](https://ieee-dataport.org/documents/deepsense-6g-large-scale-real-world-multi-modal-sensing-and-communication-dataset) |
| **DeepVerse 6G** | Digital replicas of DeepSense 6G scenarios, combining synchronized vision, LiDAR, radar, positioning, and wireless data. | [Dataset](https://deepverse6g.net/) |
| **BUPTCMCC-6G-DataAI+** | Generative channel data for AI-native air-interface research, spanning mid-band, mmWave, THz, XL-MIMO, RIS, and industrial-IoT scenarios. | [Paper](https://arxiv.org/abs/2410.10839) |
| **DeepMIMO** | DeepMIMOv4 toolchain and database of ray-tracing channel datasets for machine-learning research in wireless communications. | [Code](https://github.com/DeepMIMO/DeepMIMO) |
| **OpenNTN** | University of Bremen extension of Sionna implementing the 3GPP TR 38.811 non-terrestrial-network channel models for satellite and aerial links; version 2 targets Sionna 2.x and PyTorch (`pip install openntn`). Version 2.2.0 adds TR 38.811 rural S/Ka-band scenarios and NTN-TDL/CDL rural parameters. MIT and Apache-2.0. | [Code](https://github.com/ant-uni-bremen/OpenNTN) · [Paper](https://doi.org/10.1109/WSA65299.2025.11202820) |
| **6G-LEADER Cross-Layer Dataset** | SNS JU 6G-LEADER dataset (6GL-CLD26_v2) of 23 indoor UAV missions over a disaggregated 5G O-RAN testbed, with synchronized UAV telemetry, RAN metrics, and application QoE for 6G AI-driven analytics. CC BY 4.0. | [Dataset](https://github.com/frpaolucci/6gl-cld26-v2) |
| **WiWorld-RealData** | Real-world multimodal dataset for 6G wireless world models from BUPT: measured channel impulse responses at 3.7 GHz and 6.775 GHz aligned with multi-view and panoramic images, LiDAR, mmWave radar, and GNSS trajectories. The current public release covers one representative dual-band route. | [Dataset](https://scc.bupt.edu.cn/dataset-manage/datasets/44) · [DOI](https://doi.org/10.57760/sciencedb.40663) · [Paper](https://arxiv.org/abs/2606.24476) |
| **6G Channel Estimation Dataset** | Synthetic channel-estimation dataset and experiments. | [Code](https://github.com/ocatak/6g-channel-estimation-dataset) |
| **Propagon** | Open-source Python 6G channel-model simulator implementing 3GPP TR 38.901 (Rel-19) GSCM with spatially consistent drifting, plus sub-THz, RIS, near-field/XL-MIMO, NTN, and ISAC modules and optional GPU backends. Apache-2.0. | [Code](https://github.com/propagon/propagon) · [Docs](https://propagon.github.io/docs/) |
| **Channels4World** | Environment-scale RF dataset and Python library for wireless foundation models: 100,000 outdoor scenes with ray-traced channel evaluations across billions of BS–UE pairs. Software Apache-2.0, data CC BY 4.0. | [Paper](https://arxiv.org/abs/2611.11428) · [Package](https://pypi.org/project/channels4world/) |

## Toolkits and digital twins

| Project | Focus | Resources |
| --- | --- | --- |
| **Sionna** | GPU-accelerated, differentiable link-level simulation, ray tracing, and system-level wireless research (2.x release line since March 2026; v2.2.1, December 2026). | [Code](https://github.com/NVlabs/sionna) · [Documentation](https://nvlabs.github.io/sionna/) |
| **NIST ORCHAV** | Scenario-driven orchestration of Sionna RT simulations, with reusable propagation frames, terminal/Python analysis, and interactive visualization of actors, paths, coverage, and metrics. | [Code](https://github.com/usnistgov/ORCHAV) · [Documentation](https://github.com/usnistgov/ORCHAV/tree/main/docs) · [License](https://github.com/usnistgov/ORCHAV/blob/main/LICENSE) |
| **Sionna Research Kit** | Tutorials and reference workflows for AI-RAN prototyping with software-defined radios. | [Code](https://github.com/NVlabs/sionna-rk) · [Documentation](https://nvlabs.github.io/sionna/rk/) · [Tutorials](https://nvlabs.github.io/sionna/rk/tutorials/) |
| **Aerial CUDA-Accelerated RAN** | GPU-accelerated 5G/6G physical-layer building blocks. | [Code](https://github.com/NVIDIA/aerial-cuda-accelerated-ran) |
| **Aerial Framework** | Components and examples for accelerated RAN development. | [Code](https://github.com/NVIDIA/aerial-framework) |
| **Aerial Omniverse Digital Twin** | Site-specific digital-twin workflows for 6G and AI-RAN simulation. | [Code](https://github.com/NVIDIA/aerial-omniverse-digital-twin) |
| **6GDetCom Simulator** | DETERMINISTIC6G (Horizon Europe) OMNeT++/INET framework for data-driven simulation of deterministic end-to-end communication, including logical 5G-TSN bridges. LGPL-3.0. | [Code](https://github.com/DETERMINISTIC6G/6GDetCom_Simulator) · [Project](https://deterministic6g.eu/) |
| **ns3-ntn-toolkit** | ns-3.49-based platform for 6G non-terrestrial networks with 5G-LENA v5.2: LEO constellations, NR-NTN stacks, O-RAN control loops, THz links, and RL agents across 14 modules, with browser-run examples/datasets. GPL-2.0. | [Code](https://github.com/Muhammaduazir69/ns3-ntn-toolkit) · [Site](https://6g-ntn.live/about) |
| **NIST 5GNRad** | MATLAB ISAC link-level simulator that uses 5G NR positioning reference signals with a radar processing chain, including channels compliant with the 3GPP Release 19 TR 38.901 sensing extensions; used in 3GPP RAN1 ISAC evaluations. NIST public-domain license. | [Code](https://github.com/usnistgov/5GNRad) · [License](https://github.com/usnistgov/5GNRad/blob/main/license/license.md) |
| **Tiny-Twin** | CPU-only, full-stack digital twin for NextG cellular networks built on OpenAirInterface, supporting split 7.2 and split 8 with no GPU or SDR hardware required. OAI Public License v1.1. | [Code](https://github.com/ucsdwcsng/Tiny_Twin) · [Paper](https://arxiv.org/abs/2601.08217) |
| **6G-Bench** | Benchmark collection for evaluating AI-enabled 6G use cases. | [Code](https://github.com/maferrag/6G-Bench) |
| **NVIDIA Aerial ISAC SDK** | GPU-accelerated ISAC sensing SDK from NVIDIA Aerial Sense: SRS I/Q range-Doppler processing, clutter suppression, multistatic tracking dApps, Sionna RT scenarios, and measured SRS datasets for 5G/6G sensing research. Apache-2.0 (dataset CC BY 4.0). | [Code](https://github.com/NVIDIA/aerial-isac-sdk) · [Docs](https://nvidia.github.io/aerial-isac-sdk/) |

## Research implementations

| Project | Focus | Resources |
| --- | --- | --- |
| **Open Cloud Semantic RAN** | Cloud-native semantic communications for radio access networks. | [Code](https://github.com/6G-Cloud-RnE-Open-Hub/open-cloud-semantic-ran) |
| **EdgeGO** | Simulation and deployment code for resource sharing in massive-IoT edge computing. | [Code](https://github.com/mobinets/6G-Edge-Computing-Simulation-Deployment) · [Paper](https://ieeexplore.ieee.org/document/9375469/) |
| **6G Security** | Machine-learning experiments for wireless attack detection. | [Code](https://github.com/ocatak/6g_security) |
| **Radio Localization** | Learning-based localization for mmWave and THz systems. | [Code](https://github.com/chenhui07c8/Radio_Localization) |
| **End-to-End 6G Terahertz Networks** | Full-stack simulation artifacts for terahertz networking. | [Code](https://github.com/mychele/toward-e2e-6g-terahertz-networks) · [Paper](https://arxiv.org/abs/2005.07989) |
| **MEC-enabled UAV with IRS-assisted 6G THz Networks** | Optimization code for UAV, intelligent-reflecting-surface, and edge-computing scenarios. | [Code](https://github.com/IntelligentNetworkingLAB/MEC-enabled-UAV-with-IRS-assisted-6G-THz-Networks) |
| **LEO Satellite Coverage Maximization** | MAPPO-based deep reinforcement learning for LEO coverage in sub-THz networks. | [Code](https://github.com/IntelligentNetworkingLAB/LEO-Satellite-Coverage-Maximization-in-6G-Sub-THz-Networks-by-MAPPO-DRL) |
| **Radar-aided 6G Beam Prediction** | Radar-assisted beam prediction algorithms and real-world demonstrations. | [Code](https://github.com/umut-demirhan/Radar-aided-beam-prediction) · [Paper](https://arxiv.org/abs/2111.09676) |
| **CommLLM** | LLM-enhanced multi-agent systems for wireless communications. | [Code](https://github.com/jiangfeibo/CommLLM) · [Paper](https://arxiv.org/abs/2312.07850) |
| **LAM4PHY 6G** | Large AI models for physical-layer tasks. | [Code](https://github.com/AI4Wireless/LAM4PHY_6G) |
| **GenSC-6G** | Generative semantic communication research. | [Code](https://github.com/CQILAB-Official/GenSC-6G) |
| **VOTA** | Parallel 6G-RAN experimentation with virtualized over-the-air workloads. | [Code](https://github.com/cl0713/vota) · [Paper](https://arxiv.org/abs/2509.00130) |

## Under review

These projects look relevant but are not listed yet because their code or
license terms could not be confirmed. Pull requests that resolve these gaps are
welcome.

| Project | Why it is on hold | Resources |
| --- | --- | --- |
| **SimART** | Multimodal 6G ISAC simulation platform (ROS, Sionna ray tracing, digital-twin scenes); code is public, but no license was stated as of November 2026. | [Code](https://github.com/guchuanv-alt/SimART) · [Paper](https://arxiv.org/abs/2605.13309) |
| **3GPP-Compliant ISAC Channel Simulator** | MATLAB implementation and calibration of the TR 38.901 (v19) ISAC channel model; code is visible, but the authors reserve all rights. | [Code](https://github.com/Putirf/Implementation-and-Calibration-of-3GPP-Compliant-ISAC-Channel-Model-Simulator) · [Paper](https://arxiv.org/abs/2606.07328) |
| **Wireless World Model (WWM)** | Multimodal foundation model (JEPA-based) for spatiotemporal 6G channel prediction, beam management, and localization, trained on 800k+ ray-traced and prototype-measured samples; the authors plan to release code on GitHub and data on Zenodo after the paper is accepted; code/data not yet released as of December 2026. | [Paper](https://arxiv.org/abs/2603.25216) |
| **Great-MCD** | Unreal Engine multimodal ISAC simulator (Great-X) and UAV dataset with aligned CSI, RGB, depth, LiDAR, and radar; the Apache-2.0 repository currently holds only a README, with no code or data yet. | [Repository](https://github.com/hkw-xg/Great-MCD) · [Paper](https://arxiv.org/abs/2507.08716) |
| **Open6G+AI** | Northeastern University initiative (announced February 2026) to pre-integrate open RAN, core, and AI tooling for end-to-end 6G testing; a consolidated code release was not confirmed. | [Announcement](https://insi.northeastern.edu/news/northeastern-university-launches-open6gai-toward-an-open-source-ecosystem-to-accelerate-ai-powered-end-to-end-6g-wireless-networks/) |
| **SiGMA** | 6G research pipeline with public code (November 2026), but no license stated and redistribution of parts requires rights-holder confirmation. | [Code](https://github.com/Trans-cending/SiGMA) · [Paper](https://arxiv.org/abs/2611.20665) |
| **UAV-to-Ground CSI Dataset (DFKI/Open6GHub+)** | UAV-to-ground channel-state-information testbed/dataset (November 2026); linked repository requires sign-in/approval, so content and license could not be verified. | [Paper](https://arxiv.org/abs/2611.16644) |

## Contributing

Pull requests are welcome. Please include:

1. a stable project, code, or dataset URL;
2. a one-sentence description of its 6G relevance;
3. a paper or official project page when one is available; and
4. enough license information to establish that the artifact is open source or
   openly available.

Projects that only mention “6G” without publishing a reusable artifact may be
declined. Please update the **Last reviewed** date when performing a full link
and metadata audit.
