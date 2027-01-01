---
layout: page
title: Non-Contact Full-Field Displacement Measurement for Flexible Component Manipulation
description: 
img: assets/img/projects/MSc_thesis/tire_thesis.png
video: assets/video/projects/stress_cam/tire_tracks.mp4
poster: assets/img/projects/MSc_thesis/tire_thesis.png
importance: 1
published: true
category: work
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
</style>

<p class="project-people">
  <strong>Supervisor(s):</strong>
  <a href="https://www.kuleuven.be/wieiswie/nl/person/00055809" target="_blank" rel="noopener">Prof. dr. ir. Frank Naets</a>,
  <a href="https://www.kuleuven.be/wieiswie/nl/person/00088880" target="_blank" rel="noopener">Dr. ir. Matteo Kirchner</a>,
  <a href="https://www.kuleuven.be/wieiswie/nl/person/00139473" target="_blank" rel="noopener">Dr. Thijs Willems</a>,
  <a href="https://www.kuleuven.be/wieiswie/nl/person/00173425" target="_blank" rel="noopener">Ir. Wim Trekels</a>
  <br>
  <em>KU Leuven Mecha(tro)nic System Dynamics, Department of Mechanical Engineering</em>
</p>

<div class="project-links">
  <a href="https://lib.is/lbsn9994646740201471/representation?libis=11:1:1&lang=en" target="_blank" rel="noopener"><i class="fa-solid fa-file-pdf"></i> Paper</a>
  <a href="https://youtube.com/playlist?list=PLk7u12OaOcUUcj3x1iXRDF3MLTfziQXHx&si=ysVox3agYxeI9I5N" target="_blank" rel="noopener"><i class="fa-brands fa-youtube"></i> Video</a>
</div>

<div style="text-align: justify" markdown="1">

This thesis project addresses the challenge of **measuring and analyzing the deformation of flexible components**, when handled in dynamic environments. The goal is to develop a robust, camera-based tracking system capable of capturing motion and generating deformation profiles for use in industrial setups, with a possible extension towards extended reality (XR) interfaces for real-time quality monitoring.

The work focused on designing a **vision-based feature tracker** tailored to flexible, rigid, and unconstrained objects undergoing manipulation in scenes where the camera may itself be in motion. This required a **dual-stage tracking framework** combining a perspective coarse guess and subpixel registration techniques. Key developments involved:

- Designing a tracking pipeline that accommodates camera motion, lighting variations, and occlusions by using affine-aligned windows to follow visual features across video frames. OpenCV and Pythonic frameworks support this development.
- Implementing a partitioned reference update scheme to improve temporal consistency while minimizing drift over long tracking sequences.
- Introducing a robust patch correlation metric based on normalized cross-correlation and alignment quality, enabling filtering of spurious tracks and frame-wise deformation estimation.
- Generating deformation profiles from tracked features in the image space, which serve as proxies for physical strain or displacement patterns in the flexible object.
- Optimizing the framework for use in XR-supported environments, such as wearable camera setups, where flexible components must be tracked with minimal latency in human-in-the-loop systems.

The result is a generalizable system capable of tracking localized deformations from stereo video input, opening up new possibilities for camera-based sensing in robotics, prototyping, and assistive assembly tasks involving flexible materials. 

</div>

<figure class="project-figure">
  <img src="/assets/img/projects/MSc_thesis/ROI_Out_Of_Frame_Left.png" alt="ROI out of frame, left view">
  <img src="/assets/img/projects/MSc_thesis/Beam_Refined_Track_Left.png" alt="Refined beam tracking, left view">
  <img src="/assets/img/projects/MSc_thesis/Cluster_Beam_Left.png" alt="Cluster beam, left view">
  <div class="caption">
    Dense motion field tracked on a flexible beam specimen.
</div>
</figure>