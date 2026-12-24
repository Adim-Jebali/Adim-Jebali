<a href="https://adim-jebali.github.io/Portfolio/">
  <img src="assets/banner.svg" width="100%" alt="Adim Jebali, final-year mechatronics student at ENISo. I build robots that see, decide and move. Open to a 4-6 month robotics internship, February / March 2027.">
</a>

<p align="center">
  <a href="https://adim-jebali.github.io/Portfolio/"><img src="assets/btn-portfolio.svg" height="44" alt="Open my portfolio"></a>&nbsp;
  <a href="https://linkedin.com/in/adim-jebali"><img src="assets/btn-linkedin.svg" height="44" alt="LinkedIn"></a>&nbsp;
  <a href="mailto:adim.jebali@eniso.u-sousse.tn"><img src="assets/btn-email.svg" height="44" alt="Email"></a>
</p>

I'm a mechatronics engineering student at **ENISo** (Sousse, Tunisia). I work on the full chain of an autonomous robot: perception, localization, planning, control, and the simulation that proves it works before any hardware moves.

## Projects in motion

Real footage from the projects themselves.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/f1-twin.webp" width="100%" alt="Autonomous Formula 1 car driving in a Unity digital twin of Monza">
      <h3>Autonomous F1 digital twin, Monza</h3>
      A driverless F1 car in a Unity 6 twin of the circuit, driven by ROS 2 nodes in C++. A 100 Hz MPC follows a minimum-time trajectory on an EKF position estimate, with a <b>10 cm mean position error</b>.
      <br><br><sub>ROS 2 · C++ · Unity · MPC · EKF · LiDAR</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/fleet-command.webp" width="100%" alt="Warehouse robots moving pallets in Gazebo">
      <h3>Fleet Command, LLM multi-robot coordination</h3>
      Plain-language orders become verified transport missions for three warehouse robots. The operator confirms every plan before it runs. Docking error of <b>0.9 cm or less</b> in the demo.
      <br><br><sub>ROS 2 · Nav2 · Gazebo · LLM · Python</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/webots-arm.webp" width="100%" alt="Robotic arm picking parts from a conveyor in Webots">
      <h3>Vision-guided robotic arm</h3>
      A Webots arm that adapts its grasp to the orientation of each part on the conveyor, using a YOLOv3-OBB detector with <b>95% orientation recognition</b>.
      <br><br><sub>Webots · Python · C · OpenCV · YOLO</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/deathring.webp" width="100%" alt="Combat robots fighting in the Deathring arena">
      <h3>Deathring, ENISo Smart Challenge</h3>
      Led a team of <b>15 people</b> to build Tunisia's largest combat-robot arena, 8 m × 8 m. I wired the industrial cabinets, automated the system and led the technical direction.
      <br><br><sub>Leadership · Automation · Industrial wiring</sub>
    </td>
  </tr>
</table>

<p align="center"><a href="https://adim-jebali.github.io/Portfolio/#projects"><b>Full videos, architecture and results on my portfolio →</b></a></p>

## Code you can read here

| Repository | What it does |
|:--|:--|
| [**turtlebot3_pick_and_place**](https://github.com/Adim-Jebali/turtlebot3_pick_and_place) | Patrol, detect, approach, grasp, deliver: mobile manipulation run by a Behavior Tree, with Nav2, MoveIt and YOLO (98% detection rate) |
| [**Autonomous-mobile-robot-**](https://github.com/Adim-Jebali/Autonomous-mobile-robot-) | Mecanum AMR in Gazebo: kinematics in C++, SLAM mapping, Nav2 navigation and vision-based line following |
| [**Portfolio**](https://github.com/Adim-Jebali/Portfolio) | My website, where a small robot maps the page with its LiDAR while you read |

## Experience

| Year | Role | What I built |
|:--|:--|:--|
| **2026** | Engineering intern, **Enova Robotics** | A complete pick-and-place pipeline: 8 ROS 2 nodes, a Behavior Tree with emergency-stop priority, and a visual-servoing approach |
| **2025** | Engineering intern, **DRÄXLMAIER** | The architecture and Gazebo digital twin of an industrial logistics AMR, with SLAM and Nav2 |

## Toolbox

| Field | Tools |
|:--|:--|
| **Robotics** | ROS 2, Nav2, SLAM Toolbox, MoveIt 2, Behavior Trees, RViz |
| **Control and localization** | MPC, EKF sensor fusion, LiDAR localization, path planning, CasADi / IPOPT |
| **AI and vision** | YOLO, OpenCV, PyTorch, U-Net, reinforcement and imitation learning, LLM, NoMaD, ViNT |
| **Embedded and automation** | STM32, FreeRTOS, Arduino, CAN, SPI, I2C, UART, TIA Portal |
| **Simulation** | Gazebo, Webots, MuJoCo, Isaac Sim, Isaac Lab, Unity 6 |
| **Languages and tools** | C / C++, Python, MATLAB / Simulink, JavaScript, Git, Docker, Linux, SolidWorks (CSWP) |

I speak French (C1), English (B2) and Arabic (native). If your team builds robots, [write to me](mailto:adim.jebali@eniso.u-sousse.tn), I usually reply within a day.
