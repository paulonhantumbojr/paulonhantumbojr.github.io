---
layout: page
title: Autonomous Multi-Room Exploration with a Solo12 Quadruped
description:
img: assets/img/projects/Solo_arcs/task.png
video: assets/video/projects/solo12_arcs/solo12_output.mp4
poster: assets/img/projects/Solo_arcs/task.png
importance: 4
category: work
related_publications: true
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

  article + h2 {
    margin-top: 3rem;
    margin-bottom: -1.05rem;
  }
</style>

<p class="project-people">
  <strong>Supervisor(s):</strong>
  <a href="https://www.kuleuven.be/wieiswie/nl/person/00154092" target="_blank" rel="noopener">Dr. Alexander Badri-Spröwitz</a>,
  <a href="https://www.kuleuven.be/wieiswie/nl/person/00144904" target="_blank" rel="noopener">Dr. Renaud Detry</a>
  <br>
  <em>Department of Mechanical Engineering, KU Leuven</em>
</p>

<div class="project-links">
  <a href="https://youtu.be/FKF6UDifB-Y?si=GmZKDK7glIcHtB8g" target="_blank" rel="noopener"><i class="fa-brands fa-youtube"></i> Video</a>
</div>

<div style="text-align: justify" markdown="1">

This project involved the end-to-end development of a **finite-state-machine architecture** for the Solo12 quadruped robot {% cite grimminger2020open %}. The objective was to **autonomously explore a multi-room arena**, locate and retrieve a designated object, and execute predefined manipulation tasks, including door interaction and emergency button toggling. The work integrated **locomotion, localization and mapping, and manipulation** into a cohesive pipeline.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/Solo_arcs/fsm.png" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Overaching finite state machine for exploration task. Key: LM - Locomotion, LZ - Localization, MP - Mapping, MN - Manipulation.
</div>

**Locomotion** was driven by a Central Pattern Generator, producing pronk-like gaits parameterized by amplitude, offset, and frequency per joint. Joint control was handled using a torque-based open-loop PD controller, enabling smooth and stable motion across constrained surfaces.

**Localization** relied on a Kalman filter approach, with forward kinematics-based gait odometry providing the prediction step and RGB-D visual odometry serving as the correction step. Rotational drift was mitigated by incorporating gyroscopic measurements from the Intel RealSense D435i camera, improving orientation consistency during motion.

**Environment perception** was achieved using 2D wall reconstruction via RANSAC line fitting, combined with adaptive thresholding and contour approximation in OpenCV for door and button detection. These visual features were used to generate a spatial map and inform motion planning through a sampling-based probabilistic roadmap.

**Manipulation** behaviors included door unlatching, object retrieval under the chassis, and emergency button pressing. These actions were executed through predefined torque-based motion sequences and scheduled transitions in the finite state machine.

While a complete end-to-end autonomous pipeline was not realized, each subsystem – locomotion, localization, perception, and manipulation – was successfully implemented and validated individually.

</div>
