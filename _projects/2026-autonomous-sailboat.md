---
layout: project
title: Autonomous Sailboat Control
description: Dynamic modeling, feedback control, and interactive simulation of an autonomous sailboat.
category: Academic
priority: 10
technologies: [MATLAB, JavaScript, State-Space Modeling, Control Systems]
hide_header_image: true
image: /assets/images/autonomous-sailboat/Sailboat.png
permalink: /projects/autonomous-sailboat/
---

<p><strong>M&AE 3260 — System Dynamics and Control</strong><br>
Fall 2026</p>

## Project Overview

This project investigates the dynamic modeling and feedback control of an autonomous sailboat navigating through waypoints under environmental disturbances.

## Interactive Simulation

Sailboat Studio is an interactive simulation developed to visualize sailboat dynamics and evaluate different control strategies.

<div class="simulation-container">
  <iframe
    src="{{ '/assets/simulations/sailboat_studio_updated.html' | relative_url }}"
    title="Sailboat Studio"
    loading="lazy"
    allowfullscreen>
  </iframe>
</div>


### Simulation Features

- Open-loop, P, PI, PD, and PID control
- Adjustable controller gains
- Variable wind disturbances
- Custom waypoint trajectories
- Real-time heading and rudder telemetry
- CSV data export

<p style="margin: 25px 0;">
  <a href="{{ '/assets/simulations/sailboat_studio.html' | relative_url }}"
     target="_blank"
     rel="noopener noreferrer"
     style="display: inline-block; background: #3a3f58; color: white; padding: 12px 24px; border-radius: 6px; text-decoration: none;">
    Launch Sailboat Studio &rarr;
  </a>
</p>

## Project Status

<h2>Technical Report</h2>

<embed
  src="{{ '/assets/autonomous-sailboat/MAE3260_FinalGroupWork_report.docx.pdf' | relative_url }}#toolbar=1"
  type="application/pdf"
  width="100%"
  height="900px"
  style="border: 1px solid #ddd; border-radius: 8px;">

<p style="text-align: center;">
  <a href="{{ '/assets/autonomous-sailboat/MAE3260_FinalGroupWork_report.docx.pdf' | relative_url }}"
     target="_blank" rel="noopener noreferrer">
    View Full Technical Report &rarr;
  </a>
</p>