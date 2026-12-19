---
layout: page
title: "OpenXR: Eye-in-Hand Telerobotics"
description: 
img: assets/img/projects/XR_teleop/scene_1.jpg
video: assets/video/projects/xr_teleop/xr_control.mp4
poster: assets/img/projects/XR_teleop/scene_1.jpg
importance: 6
category: work
published: true
---

<style>
  .post-title, .page-title, h1.post-title { text-align: center; }
  .project-links { display: flex; flex-wrap: wrap; justify-content: center; gap: 0.5rem; margin: 1rem 0 1.5rem; clear: both; }
  .project-links a {
    padding: 0.25rem 0.9rem;
    border: 1px solid var(--global-theme-color);
    border-radius: 999px;
    font-size: 0.85rem;
    color: var(--global-theme-color);
    text-decoration: none;
  }
  .project-links a:hover { background: var(--global-theme-color); color: var(--global-bg-color); }

  .project-people { text-align: center; margin: 0.5rem 0 1rem; font-size: 0.95rem; color: var(--global-text-color-light); clear: both; }
  .project-people a { color: var(--global-theme-color); }

  .project-figure { text-align: center; margin: 1.5rem 0; clear: both; }
  .project-figure img { width: 65%; height: auto; display: block; margin: 0 auto 1rem; }
  .project-figure figcaption { font-size: 0.9rem; color: var(--global-text-color-light); }
  @media (max-width: 767px) { .project-figure img { width: 100%; } }

  .img-pair { display: flex; gap: 1rem; align-items: flex-start; }
  .img-pair > div:first-child { flex: 1.053 1 0; min-width: 0; }
  .img-pair > div:last-child  { flex: 1 1 0; min-width: 0; }
  .img-pair img { width: 100%; height: auto; }
  @media (max-width: 767px) {
    .img-pair { flex-direction: column; }
    .img-pair > div { flex: none; width: 100%; }
  }
</style>

<p class="project-people">
  <strong>Supervisor(s):</strong>
  <a href="https://profiles.uts.edu.au/Marc.Carmichael" target="_blank" rel="noopener">Dr. Marc Carmichael</a>
  <br>
  <em>FEIT, University of Technology Sydney</em>
</p>

<div class="project-links">
  <a href="https://www.youtube.com/watch?v=hNBtCGlBTSA" target="_blank" rel="noopener"><i class="fa-brands fa-youtube"></i> Video</a>
  <a href="https://github.com/paulonhantumbojr/sawyer_vr_teleop" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Code</a>
</div>

<div style="text-align: justify" markdown="1">

Conducted under the UTS Robotics Fieldwork program in collaboration with the UTS Robotics Institute, this project explored novel approaches to **teleoperation through immersive human-robot interaction**. The work aimed to enhance robotic manipulation in complex or inaccessible environments by **embedding virtual reality (VR)** into the control loop of robotic systems, particularly in mobile pick-and-place scenarios.

The project involved the design and development of an **eye-in-hand VR teleoperation system** for the Sawyer 7-DOF robotic manipulator, enabling intuitive remote pick-and-place control. Traditional teleoperation interfaces often rely on joystick or third-person control schemes, limiting spatial awareness and responsiveness. This project aimed to replace that paradigm by delivering a first-person, embodied user experience through immersive mixed reality. 

At the core of the system was a Meta Quest 3 headset, which streamed a live feed from an Intel RealSense D435i camera mounted on the robot's end-effector (i.e., the  **eye-in-hand** configuration). The video stream was integrated into a Unity3D environment designed to represent the robot's pose and workspace in real time. Key development elements included:

- **ROS Integration:** Used to interface with the Sawyer robot, manage sensor data, and publish joint states to allow for state tracking and perception. A ROS-Unity bridge enabled real-time communication between the physical system and the virtual interface.
- **Video Streaming:** A custom pipeline using ROS image transport with compressed image encoding enabled a smooth video stream into Unity. The D435i camera feed was overlaid onto the user's viewport, offering a true 'robot's-eye view'.
- **VR Control Interface:** Unity's XR Interaction Toolkit and Quest 3 controller mapping were used to generate motion commands from the operator's hand gestures and arm motion, creating a direct control interface. Pose targets from the VR controllers were transformed into robot reference frames and streamed to ROS.
- **Motion Control:** The Sawyer robot's Cartesian motion was controlled using a MoveIt!-based trajectory planner, with real-time trajectory generation and inverse kinematics handled on the ROS side. Smoothness and safety constraints were applied to respect the robot's velocity and acceleration limits.

The result was a seamless mixed-reality robotic interface where users could operate the robot remotely as if 'from the inside', significantly improving usability in teleoperation scenarios involving occlusion, precision, or confined workspaces.

</div>
