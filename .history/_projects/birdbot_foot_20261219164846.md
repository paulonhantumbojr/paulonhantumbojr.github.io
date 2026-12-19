---
layout: page
title: Dinosaur-Inspired Multi-toed Robot Feet for Agile Bipedal Locomotion
description: 
img: assets/img/projects/Birdbot/bird_3f.png
video: assets/video/projects/birdbot/birdbot_run.mp4
poster: assets/img/projects/Birdbot/bird_3f.png
importance: 3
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
  <a href="https://www.kuleuven.be/wieiswie/nl/person/00154092" target="_blank" rel="noopener">Dr. Alexander Badri-Spröwitz</a>
  <br>
  <em>Department of Mechanical Engineering, KU Leuven</em>
</p>

<div class="project-links">
  <a href="https://youtu.be/mS8Wejao8XY?si=y2YntRgSMKUvxHRy" target="_blank" rel="noopener"><i class="fa-brands fa-youtube"></i> Video</a>
</div>

<div style="text-align: justify" markdown="1">

This research project explored biologically inspired leg morphology by studying **three-toed bird foot anatomy** and its interactions with **muddy substrates**. The project aimed to assess whether a **self-folding robotic toe configuration** reduces substrate pull-out effort during gait, enhancing locomotion efficiency on soft terrains.

Building upon the BirdBot framework {% cite badri2022birdbot %}, this project focused on designing and implementing a modified bipedal robot with **multi-segmented toes capable of passive folding**. A comprehensive engineering analysis was made drawing from bird biomechanics towards the physical foot prototype which was experimentally validated. Key contributions included:

- Specification derivation from biological gait analysis to guide mechanical design choices.
- Functional decomposition of joint actuation requirements, enabling the addition of an articulated toe segment.
- Development of a hip-knee actuated walking prototype using Dynamixel motors, with passive spring-tendon elements for the ankle and toes.
- Implementation of a Central Pattern Generator for feedforward control of gait generating smooth transitions.
- Use of integrated load cells to measure tendon forces and joint torques in real time.
- Development of a microfiber sock to safeguard the integrity of the toe components.
- Experimental trials conducted on a compliant mud-like substrate to evaluate the energy efficiency and pull-out dynamics of self-folding versus rigid foot designs.

The platform was constrained to a 2D plane to simplify the experimental setup and enhance measurement repeatability. Comparative gait analysis between a rigid and self-folding foot design was carried out based on effort, force distribution, toe trajectory, and joint torque measurements.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/Birdbot/setup.png" title="Experimental Setup" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Modified Birdbot Setup.
</div>

</div>
