# 🛡️ Autonomous SteelDome Air Defense Turret (`STM32F446RE` + `YOLO26` + `10 W` Laser) — TEKNOFEST 2026

<p align="left">
  <img src="https://img.shields.io/badge/Tools-SolidWorks_%7C_EPLAN_%7C_Python_%7C_Webots-blue" alt="Tools" />
  <img src="https://img.shields.io/badge/Hardware-STM32F446RE_%7C_ZED_2i_%7C_NEMA_34_%7C_LT--80W-orange" alt="Hardware" />
  <img src="https://img.shields.io/badge/AI_%26_Control-YOLO26_%7C_Singer_KF_%7C_TOPSIS_%7C_100Hz-purple" alt="AI and Control" />
  <img src="https://img.shields.io/badge/Scores-PDR_94%2F100_(Top_10)_%7C_CDR_88.33%2F100-brightgreen" alt="Competition Scores" />
</p>

<p align="center">
  <img src="media/teknofest_2026_steeldome_competition_banner.jpg" alt="TEKNOFEST 2026 SteelDome Air Defense Systems Competition Banner" width="90%" />
</p>

---

## 📌 Project Overview

Developed by Team **TEKNOSUDAN-NS** (Team ID `865585`, Application ID `4804979`) for the **TEKNOFEST 2026 SteelDome Air Defense Systems Competition**, this project engineers a distributed, autonomous 2-DOF counter-UAV turret combining **stereoscopic 3D vision**, **closed-loop hybrid servo motion control**, **collimated laser engagement**, and a **multi-layered fail-safe architecture**. The team achieved **`94 / 100` on the Preliminary Design Report (PDR)**—placing in the **Top `10` teams in the competition**—and **`88.33 / 100` on the Critical Design Report (CDR)**. The system separates high-level AI perception and tactical decision-making (Python, **YOLO26**, **ZED SDK**, **OpenCV**, **ONNX Runtime** on an **RTX 4060** edge PC) from deterministic low-level actuation and hardware safety supervision (**Embedded C** on an **STM32F446RE Nucleo**). Targets are detected at `30 Hz` using an NMS-free **7-class YOLO26** model, prioritized via **TOPSIS** with hysteresis protection, tracked by a `100 Hz` **Singer Kalman Filter**, and engaged across `0–15 m` using a **`450 nm` laser module** (`≈ 10 W` actual optical output) equipped with a **`5×` Galilean beam expander**. A `30 mm` hollow-bore Pan shaft eliminates slip rings while dual-stacked **6010-2RS** bearings, **HTD 8M** belts, and **HSS86** closed-loop drivers deliver zero-backlash tracking.

---

## ⚙️ System Specifications & Design Parameters

### Mechanical & Kinematic Specifications

| Parameter | Specification |
| :--- | :--- |
| **Overall Dimensions (`L × W × H`)** | `500.5 mm × 500.5 mm × 599.56 mm` (internal base: `470.5 × 470.5 mm`) |
| **Chassis Material & Process** | High-density **eSUN PLA Basic** (`1.75 mm`), FDM 3D printed (`85%` cubic infill, `6` wall perimeters, `15 mm` effective wall thickness) |
| **Pan Axis (Yaw) Range** | `360°` mechanical capability, software-limited to **`±135°`** (protects internal cable harness) |
| **Tilt Axis (Pitch) Range** | **`-20°` to `+85°`** |
| **Pan Transmission (`1:2` Reduction)** | **HTD 8M** belt (`20 mm` width, `600 mm` length, `75` teeth), `178.18 mm` center-to-center; `20T`/`40T` pulleys |
| **Tilt Transmission** | **HTD 8M** belt, `135.62 mm` center-to-center; `181.40 mm × Ø25 mm` horizontal shaft |
| **Main Bearing & Cable Conduit** | Dual-stacked **6010-2RS** bearings (`50 × 80 × 16 mm` each, `32 mm` total width) + **`30 mm` hollow bore** |
| **Environmental Envelope** | **`-10 °C` to `+45 °C`**, **IP66** camera enclosure with hydrophobic nano-coated optical window |
| **Passive Thermal Management** | Ventilation louvers (`5 × 190 mm` sides, `5 × 130 mm` rear, `3` front slots) + `200 × 230 mm` service door |

### Electronics, Vision, Optical & Safety Specifications

| Subsystem | Key Hardware / Interface | Rating / Performance Spec |
| :--- | :--- | :--- |
| **Edge Vision Computer** | **AMD Ryzen 7 7435HS** (`3.10 GHz`) + **RTX 4060** (`8 GB` VRAM) + `16 GB` DDR5 (`4800 MT/s`) | **ZED 2i** capture at `60 Hz`, **YOLO26** / tracking at `30 Hz`, **Singer KF** control at `100 Hz`, GUI at `25 Hz` |
| **Embedded Controller** | **STM32F446RE Nucleo** on custom carrier PCB | Deterministic `TIM1` pulse generation, `74HCT245` (`3.3 V → 5 V`) level shifting, `250 ms` **IWDG** |
| **Actuators & Drivers** | `2×` **NEMA 34** Hybrid Stepper (`4 Nm`) + `2×` **HSS86** Closed-Loop Drivers | Optical isolation, encoder feedback, `PUL ≥ 10 µs`, `DIR setup ≥ 5 µs`, active-low `ENA` |
| **Stereo Camera** | **ZED 2i Stereo Camera** | `60 Hz` stereoscopic RGB-D + `400 Hz` IMU for camera motion compensation (**IMU-GMC**) |
| **Laser Payload & Optics** | **LT-80W** (`12 V` TTL, `450 nm`, `≈ 10 W` actual optical output) + **`5×` Galilean Beam Expander** | `3–3.5 A` constant-current buck driver, AR-coated fused silica (`450 nm`), `0–15 m` range |
| **Power & Protection** | **`220 V` AC** mains → **Schneider `iC60H` 2P `20 A` C** breaker + **`10 A` inline fuse** + **HS `4205` `25 A` contactor** | Split rails: **`48 V` AC** (`900 W` isolated CNC transformer) + **`12 V` DC** (**Meanwell LRS-150-12**) + USB-isolated `5 V / 3.3 V` logic |
| **Telemetry Protocol (`IF-04`)** | `12-byte` COBS-framed binary UART (`115200 8N1`) | `CRC-8/AUTOSAR` (`0x2F`), **`1.04 ms`/frame** worst-case latency, `50 ms` (`5`-frame) lockout |

### Bill of Materials (BOM — Reported Prototype Costs)

| Category | Component / Model | Qty | Unit Price (`TRY`) | Total (`TRY`) |
| :--- | :--- | :---: | :---: | :---: |
| Power & Safety | **Meanwell LRS-150-12** Power Supply | `1` | `900.94` | `900.94` |
| Power & Safety | **`48 V` AC** Insulated CNC Transformer (`900 W`, `3` outputs) | `1` | `3,145.25` | `3,145.25` |
| Power & Safety | **Silent HS 4205 `25 A`** Contactor | `1` | `195.00` | `195.00` |
| Power & Safety | **Schneider `iC60H` 2P `20 A` C** Circuit Breaker | `1` | `992.88` | `992.88` |
| Power & Safety | Emergency Stop Button, Fuses, Wiring & PCB Consumables | `1` | `700.00` | `700.00` |
| Motion & Guidance | **STM32F446RE Nucleo** Microcontroller | `1` | `2,045.75` | `2,045.75` |
| Motion & Guidance | **`4 Nm` Hybrid Stepper Motor** (NEMA 34) | `2` | `4,365.00` | `8,730.00` |
| Motion & Guidance | **HSS86** Hybrid Servo Driver | `2` | `5,670.00` | `11,340.00` |
| Vision | **ZED 2i** Stereo Camera | `1` | `24,200.00` | `24,200.00` |
| Firing System | **LT-80W `12 V` TTL** Laser Module (`450 nm`) | `1` | `18,235.77` | `18,235.77` |
| Firing System | **`5×` Fused Silica Galilean Beam Expander** (`AR 450 nm`) | `1` | `1,000.00` | `1,000.00` |
| Mechanical | **eSUN PLA Basic `1.75 mm`** Filament (`1 kg`/roll) | `10` | `653.64` | `6,536.40` |
| Mechanical | **Metal Deposu `10×10 mm`** Aluminum U-Profile (`9 mm` width) | `1` | `249.41` | `249.41` |
| **Total** | **Itemized BOM Total** | — | — | **`78,271.40 TRY`** |

---

## 🏗️ System Architecture & Methodology

### 1. Distributed Hardware Architecture & Mechanical CAD Design
Early prototyping revealed timing jitter when running computer vision and motor control on the same layer. Consequently, the platform separates **Vision & Detection** (external GPU PC + **ZED 2i**) from **Motion & Guidance** (**STM32F446RE** + **HSS86** drivers), **Power & Safety** (**EPLAN** schematic), and the **Firing System**. Inside the base, heavy ferromagnetic components and the lower **NEMA 34** motor keep the center of gravity ultra-low, while the `30 mm` hollow bore routes camera and laser cables internally with zero twisting.

<p align="center">
  <img src="media/system_architecture_block_diagram.jpg" alt="Distributed Air Defense System Block Diagram" width="90%" />
</p>

<p align="center">
  <img src="media/turret_multiview_cad_dimensions.png" alt="Multi-View SolidWorks Orthographic CAD Drawing with Dimensions and Shaded Render" width="92%" /><br/>
  <img src="media/turret_exploded_cad_view.png" alt="Exploded CAD Assembly View of the 2-DOF Air Defense Turret" width="75%" /><br/>
  <img src="media/pan_hollow_shaft_dual_bearings.png" alt="Hollow-Bore Pan Shaft with Dual-Stacked 6010-2RS Bearings and Driven Pulley" width="85%" /><br/>
  <img src="media/pan_axis_belt_drive_section.png" alt="Cross-Section CAD of Pan-Axis HTD 8M Belt Drive Mechanism" width="80%" /><br/>
  <img src="media/tilt_axis_laser_pulley_assembly.png" alt="Laser Module, Collimating Lens Mount, and Tilt-Axis Pulley Configuration" width="80%" />
</p>

### 2. Power, Safety & Custom STM32 Carrier PCB
The `220 V` AC mains input feeds a **Schneider `iC60H` 2P `20 A` C** breaker, `10 A` inline protection, and an industrial **Emergency Stop (E-Stop)** contactor that mechanically disconnects both the `48 V` AC motor transformer and the `12 V` DC laser supply simultaneously. Because the **STM32F446RE** is USB-powered and optoisolated from motor drivers, it retains last-known turret orientation (*"Black Box"* recovery) even after an E-Stop event.

<p align="center">
  <img src="media/power_and_safety_eplan_schematic.jpg" alt="EPLAN Power and Safety Electrical Schematic" width="85%" />
</p>

<p align="center">
  <img src="media/motion_and_guidance_wiring_diagram.jpg" alt="STM32F446RE to Dual HSS86 Drivers and NEMA 34 Closed-Loop Wiring Diagram" width="90%" />
</p>

<p align="center">
  <img src="media/stm32_interface_pcb_3d_render.jpg" alt="3D Render of Custom STM32F446RE Nucleo Carrier PCB with Screw Terminals" width="75%" /><br/>
  <img src="media/stm32_interface_pcb_bottom_layer.jpg" alt="Bottom Copper Layer Routing of Custom STM32 Carrier PCB" width="75%" />
</p>

### 3. Perception, Tracking, TOPSIS & Triple-Layer IFF Pipeline
- **7-Class `YOLO26` Detection (NMS-Free):** Replaces **YOLOv8** with an NMS-free single-pass detector trained on `active_drone`, `active_helicopter`, `active_missile`, `active_f16`, `passive_foe`, `target` (red balloon), and `friendly_asset` (cyan airframe) — delivering up to **`43%` faster inference** with lower VRAM usage.
- **Threat Prioritization (`TOPSIS` + Hysteresis):** Ranks confirmed hostiles by class tier and range gate: **F-16** (`30 pts`, `10–15 m`) → **Helicopter / Missile** (`20 pts`, `5–15 m`) → **Mini-UAV** (`10 pts`, `0–15 m`), using geometric ties and hysteresis margins to prevent target-switching chatter.
- **Ballistic & Kinematic Compensation:** Solves inverse kinematics directly to the **balloon centroid**, applying **parallax correction** (`< 5 m`), **Singer KF lead-angle prediction** ($\tau_{delay} \approx 20\text{–}50\text{ ms}$), and **`400 Hz` IMU camera motion compensation** (`≈ 0.2 ms` vs. `10–15 ms` optical flow).
- **Dual-Path IFF & Hardware Safety:** Combines neural classification with an independent **OpenCV HSV** check (`#F50A0A` hostile vs. `#00A3E0` friendly), `3-of-5` frame voting, **default-deny** inhibition if cyan exceeds `15%`, and a **`< 1 µs` GPIO hardware interrupt** to cut laser firing instantaneously.

<p align="center">
  <img src="media/system_control_and_safety_flowchart.png" alt="Operational Control and Safety Logic Flowchart" width="80%" /><br/>
  <img src="media/system_sequence_diagram_estop.png" alt="System Inter-Component Sequence Diagram with Watchdog and E-Stop Cutoff" width="90%" />
</p>

### 4. PyQt5 Operator Control Station (OCS)
The decoupled **PyQt5** Operator Control Station runs in a separate thread (`queue.Queue` + `pyqtSignal`) at `25 Hz` telemetry refresh, exposing three competition stages alongside a persistent global **E-Stop** override:

<p align="center">
  <img src="media/ocs_gui_stage1_manual_mode.png" alt="SteelDome Control Station Stage 1: Manual Control Mode" width="88%" /><br/>
  <img src="media/ocs_gui_stage2_swarm_tracking.png" alt="SteelDome Control Station Stage 2: Autonomous Swarm Tracking" width="88%" /><br/>
  <img src="media/ocs_gui_stage3_autonomous_iff.png" alt="SteelDome Control Station Stage 3: Autonomous IFF Engagement" width="88%" />
</p>

---

## 📊 Results, Competition Scores & Project Planning

### Official TEKNOFEST 2026 Evaluation Scores

| Evaluation Milestone | Official Score | Competition Standing |
| :--- | :---: | :--- |
| **Preliminary Design Report (PDR)** | **`94.00 / 100`** | **Top `10` teams in the competition** |
| **Critical Design Report (CDR)** | **`88.33 / 100`** | Advanced to build, integration & testing phase |

### Planned Verification & Acceptance Criteria (CDR Phase)

| Test Category | Test Environment / Equipment | Target Acceptance Criteria | Current Status |
| :--- | :--- | :--- | :---: |
| **SITL Virtualization** | **Webots** + **URDF** + Windows Hyper-V | Continuous target lock with kinematics latency **`< 50 ms`** | Planned / Ongoing |
| **Edge AI Inference** | **ZED 2i** + RTX 4060 PC (`5–15 m`) | Stable **`30 FPS`** (`≈ 4.2 ms` inference inside `33.3 ms` budget) | Planned |
| **Mechanical & Kinematic** | Turret + **NEMA 34** / **HSS86** + inclinometer | **`90°` yaw reversals**, zero encoder overshoot, no PLA micro-fractures | Planned |
| **Optical Laser Engagement** | **LT-80W** + `5×` beam expander (`5, 10, 15 m`) | Burst target red balloon within **`2.0 s`** exposure at `15 m` | Planned |

*(Measured end-to-end outdoor tracking accuracy, settling time, and field engagement trial logs are `[TBD]` pending final competition tests.)*

### Project Timeline & Subsystem Budget Allocation

<p align="center">
  <img src="media/project_development_timeline_2026.png" alt="TEKNOFEST 2026 7-Phase Project Development Timeline" width="90%" /><br/>
  <img src="media/subsystem_budget_allocation_chart.png" alt="Subsystem Budget Allocation Donut Chart" width="60%" /><br/>
  <img src="media/bill_of_materials_and_cost_table.png" alt="Bill of Materials and Prototype Cost Breakdown Table" width="90%" />
</p>

### Risk Analysis & Mitigation Matrix

<p align="center">
  <img src="media/risk_analysis_and_mitigation_matrix_dark.png" alt="Air Defense System Risk Analysis and Mitigation Matrix" width="92%" />
</p>

---

## 🧠 Engineering Insights, Trade-Offs & Notes

1. **PLA High-Density 3D Printing vs. CNC Aluminum Chassis:** After PDR dynamic load reviews, the original aluminum frame was replaced with **`85%` cubic-infill PLA** (`6` perimeters, `15 mm` walls). This substantially reduced rotational inertia for faster angular acceleration, improved micro-vibration damping for optical stability, enabled single-step printing of the complex `30 mm` hollow shaft and stepped bores, and added inherent electrical isolation for the `220 V` / `48 V` base electronics.
2. **Upgrading from `YOLOv8` to NMS-Free `YOLO26`:** Eliminating Non-Maximum Suppression post-processing cuts inference spikes and VRAM overhead on the `8 GB` **RTX 4060**, achieving up to **`43%` faster inference** and deterministic `30 Hz` synchronization with the `60 Hz` **ZED 2i** stereo stream.
3. **Eliminating Slip Rings via a `30 mm` Hollow-Bore Shaft:** Routing camera USB and `12 V` laser cables through the vertical shaft center prevents latency-inducing slip-ring noise and contact wear, while software-limiting Pan to **`±135°`** guarantees cable longevity during continuous engagements.
4. **Closed-Loop `HSS86` Drivers & EMI Isolation:** Open-loop steppers suffered step loss under aggressive target reversals, so **`4 Nm` NEMA 34** motors paired with encoder-feedback **HSS86** drivers were adopted. Separating power (`18 AWG`) and signal (`22 AWG`) harnesses, using built-in optoisolators, and shielding encoder cables eliminated motor-induced EMI.
5. **Triple-Layer Safe-Hold (`M3`) Design:** No single software crash, UART drop, or MOSFET short can cause unintended firing. **COBS + `CRC-8`** validation locks out actuators after `50 ms` (`5` missed frames), the **STM32 IWDG** supervises at `250 ms`, the **`< 1 µs` IFF interrupt** overrides friendly detections, and the physical **E-Stop contactor** hard-cuts `220 V` mains.

---

## 📂 Repository Structure & Downloads

* 📄 **[Download Critical Design Report (PDF)](files/Critical_Design_Report.pdf)** *(30 pages — Score: `88.33 / 100`)*
* 📄 **[Download Preliminary Design Report (PDF)](files/Preliminary_Design_Report.pdf)** *(10 pages — Score: `94.00 / 100`, Top `10` Teams)*
* 🖼️ **`media/`** - Official competition banner, distributed block diagram, multi-view/exploded SolidWorks CAD, hollow-bore shaft & belt-drive assemblies, laser/tilt assembly, EPLAN Power & Safety schematic, STM32/HSS86 wiring diagram, custom STM32 carrier PCB renders, PyQt5 OCS GUIs (Stages 1–3), operational flowchart & sequence diagram, 7-phase timeline, budget donut chart, BOM cost table, and risk mitigation matrices.
* 📂 **`files/`** - `Critical_Design_Report.pdf` and `Preliminary_Design_Report.pdf`.

---

### Missing / Pending Values (`[TBD]`)
- Measured SITL lock latency, outdoor **YOLO26** `mAP` / FPS benchmarks, and `90°` step-response settling time (from planned CDR test campaign).
- Field optical test results confirming exact `450 nm` beam spot diameter and balloon burst times at `5 m`, `10 m`, and `15 m`.
- Total assembled turret mass (`kg`) and measured peak power draw (`W`) under simultaneous dual-axis slewing and laser firing.
