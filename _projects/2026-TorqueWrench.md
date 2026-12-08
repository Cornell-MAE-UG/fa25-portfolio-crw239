---
layout: project
title: Torque Wrench Redesign
description: CAD and finite element analysis of a 3/8-inch square-drive torque wrench
technologies: ["Autodesk Fusion", "ANSYS Mechanical", "Python"]
image: /assets/images/TorqueCover.png
---

We present a redesigned horizontally indicating torque wrench rated for 600 in·lbf. We provide comparisons between an M42 steel baseline model and an AISI 4340 redesign using beam calculations, a Python design sweep, and finite element analysis in ANSYS.

At the rated torque, the redesign’s simulated lateral deflection increased from **0.466 in to 1.530 in**, exceeding our **1.000-in** deflection design target. The stress analysis also showed that peak longitudinal stress occurred near the square-drive transition, identifying where further validation should focus.

## Project Report

<p>
  <a href="{{ '/assets/Torque%20Wrench%20Report.pdf' | relative_url }}">
    Open the full report (PDF)
  </a>
</p>

<iframe
  src="{{ '/assets/Torque%20Wrench%20Report.pdf' | relative_url }}"
  title="Torque Wrench Redesign Report"
  width="100%"
  height="800"
  style="border: 0;">
</iframe>