# Hey there, I'm Harsh Patnaik 👋

<p align="left">
  <a href="https://github.com/Ox0Ox/Resume/blob/main/Resume.pdf">
    <img src="https://img.shields.io/badge/View_Resume-FF5722?style=for-the-badge&logo=googledrive&logoColor=white" alt="Resume" />
  </a>
</p>

## 🚀 About Me
- 🎓 **Pre-final-year Electronics and Communication Engineering** student at **PES University, Bengaluru**.
- ⚙️ Focused on **Systems Engineering, Autonomous Systems, UAV Dynamics & Control, and Hardware-Software Integration**.
- 🤖 Experienced in robotics simulation, PX4/ROS 2 development, embedded systems, PCB design, and HIL/SIL validation.
- 📫 Reach me at **harshpatnaik133@gmail.com**.

---

## 🛠️ Tech Stack & Skills

### 🤖 Robotics, Autonomy & Simulation
<p align="left">
  <img src="https://img.shields.io/badge/ROS_2_Humble-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2" />
  <img src="https://img.shields.io/badge/PX4-3776AB?style=flat-square&logoColor=white" alt="PX4" />
  <img src="https://img.shields.io/badge/Gazebo-FFAB40?style=flat-square&logoColor=black" alt="Gazebo" />
  <img src="https://img.shields.io/badge/Betaflight-EC1C24?style=flat-square&logoColor=white" alt="Betaflight" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/PID_&_Feedforward_Tuning-008080?style=flat-square&logoColor=white" alt="PID and Feedforward" />
</p>

### ✈️ CAD, Aerodynamics & Systems Analysis
<p align="left">
  <img src="https://img.shields.io/badge/SolidWorks-E2231A?style=flat-square&logoColor=white" alt="SolidWorks" />
  <img src="https://img.shields.io/badge/CFD_Analysis-00599C?style=flat-square&logoColor=white" alt="CFD" />
  <img src="https://img.shields.io/badge/Propulsion_&_Thermal_Sizing-FF6F00?style=flat-square&logoColor=white" alt="Propulsion and Thermal Sizing" />
  <img src="https://img.shields.io/badge/Kinematics-6A5ACD?style=flat-square&logoColor=white" alt="Kinematics" />
</p>

### 🔌 Hardware, Embedded Systems & PCB Design
<p align="left">
  <img src="https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" alt="STM32" />
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32" />
  <img src="https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white" alt="Arduino" />
  <img src="https://img.shields.io/badge/PCB_Design-00897B?style=flat-square&logoColor=white" alt="PCB Design" />
  <img src="https://img.shields.io/badge/EasyEDA-1765F6?style=flat-square&logoColor=white" alt="EasyEDA" />
  <img src="https://img.shields.io/badge/CAN_Bus-555555?style=flat-square&logoColor=white" alt="CAN Bus" />
  <img src="https://img.shields.io/badge/ELRS_RF-FF9800?style=flat-square&logoColor=white" alt="ELRS" />
  <img src="https://img.shields.io/badge/Hardware_Diagnostics-607D8B?style=flat-square&logoColor=white" alt="Hardware Diagnostics" />
</p>

### 💻 Programming, Communication & Engineering Tools
<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C" />
  <img src="https://img.shields.io/badge/WebSockets-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="WebSockets" />
  <img src="https://img.shields.io/badge/UART_|_I2C_|_SPI-455A64?style=flat-square&logoColor=white" alt="UART I2C SPI" />
  <img src="https://img.shields.io/badge/HTML5_Canvas-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5 Canvas" />
  <img src="https://img.shields.io/badge/GNU_Radio-FF6600?style=flat-square&logoColor=white" alt="GNU Radio" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white" alt="VS Code" />
  <img src="https://img.shields.io/badge/PlotJuggler-4B0082?style=flat-square&logoColor=white" alt="PlotJuggler" />
</p>

---

## 🏆 Featured Projects

### Advanced BVLOS Hybrid VTOL UAV *(Proprietary Architecture)*
**Role:** Lead Systems Designer  
**Technologies:** Systems Engineering · PX4 · Powertrain Architecture · Aerodynamics · SolidWorks · Ansys Fluent · MIT QPROP · Kinematics · Conceptual Design

- Engineered a **2.0 m blended-wing-body (BWB)** UAV in SolidWorks, cross-validating **15.5–16.4 bare L/D** (**12.0–12.5 operational trimmed L/D**) across a dual-solver 24-point CFD study (Ansys Fluent RANS & SolidWorks) and structural core shear safety with **FoS = 2.66**.
- Designed a phase-specific thrust-vectoring propulsion architecture calibrated across **29,997 MIT QPROP** blade-element operating points, integrating propulsion allocation matrices, stall derating, kinematic torque balancing, and stator thermal constraints.
- Validated actuator mixing and control allocation across VTOL transition phases using **PX4 SITL and Gazebo**.
- Architected decoupled split-compute avionics, dual-phase thermal management, encrypted cellular BVLOS telemetry with **Galileo OSNMA** authentication / GNSS-denied fallback, and a segregated FTS + ballistic parachute failsafe (**5.4 m/s descent rate**).
- Validated BVLOS mission margins using sim-to-real drag buffers, **+10% weather penalties**, and a **20% battery landing reserve (80% usable DoD)** on a fault-isolated dual-12S power bus.
- Conceptualized rib-segmented BWB packaging with modular internal/external payload bays for single-person transport and rapid field assembly.
- Achieved projected performance of **8–9 kg payload and 140–155 km pure cruise range**, delivering **70–90% higher payload capacity and ~1.5× cruise range** compared with comparable 2 m-class commercial VTOL platforms.

---

### e-Yantra Robotics Competition (eYRC 2025) – Stage 2 Qualifier
**Role:** Robotics & Drone Engineer  
**Technologies:** ROS 2 Humble · Python · Gazebo · Betaflight · OpenCV · ELRS · Embedded Electronics

- Integrated an indoor ROS 2 UAV testbed combining overhead-camera localization with an ELRS RF bridge to a Betaflight-controlled drone.
- Achieved **±0.4 m positional accuracy** using PID-based stabilization and velocity damping.
- Developed a non-blocking ROS 2 Action Server/Client framework supporting concurrent navigation, real-time telemetry, and stabilization.
- Built an OpenCV-based overhead vision pipeline using adaptive colour thresholding for robust plant and asset detection under variable lighting.
- Analysed flight telemetry to tune filters, voltage feedforward, and PWM ramping, reducing oscillations and current spikes.
- Integrated a **CrazyF405HD flight controller** and resolved ESC compatibility mismatches.
- Designed compact **555-timer-based latching circuits** with LED feedback for reliable pesticide payload state retention.

---

### Vega Racing Electric
**Role:** Electronics & Hardware Integration Engineer  
**Technologies:** Embedded Systems · Data Acquisition · LV Architecture · Wiring Harness · Telemetry · PCB Design

- Collaborated on building and wiring the Low-Voltage (LV) distribution box; performed multimeter-based continuity mapping, pinout verification, and electrical isolation checks.
- Designed the schematic and PCB layout for a **24V STM32F407 steering controller**, integrating dual H-bridges, CAN transceivers, watchdog circuitry, and encoder interfaces.
- Collaborated on the vehicle telemetry and data-acquisition architecture, integrating subsystem sensor streams into a real-time driver dashboard interface.

---

### BVLOS Autonomous Rover & Fault-Tolerant GCS Testbed
**Role:** Systems & Simulation Engineer  
**Technologies:** ROS 2 Humble · Gazebo · LiDAR Localization · Weighted Dijkstra · WebSockets · Python · HTML5 Canvas

- Built a split-compute rover simulation using **Gazebo and ROS 2**, decoupled from a WebSocket-based HTML5 Ground Control Station (GCS).
- Developed a Python-based **Weighted Dijkstra path-planning node** with line-of-sight waypoint smoothing and terrain-scaled velocity limits across multi-cost zones.
- Implemented a GPS-denied localization fallback node that clusters **180-sample LiDAR scans** against 12 fixed landmarks during simulated GNSS outages.
- Engineered fault-tolerant telemetry with adaptive payload shedding at **30% packet loss** and buffering of **250 path coordinates** during cellular communication blackouts.

### **VigilAI**
* **Focus:** AI Misinformation Checker using **Gemini API** and **Python**.
* **Tech:** Multi-modal content extraction (audio, keyframes) for platform-wide detection.

---

## 🔗 Connect with Me

  <a href="https://www.linkedin.com/in/harsh-patnaik-188a4b325/">
    <img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/Ox0Ox">
    <img src="https://img.shields.io/badge/GitHub-%23121011.svg?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>


