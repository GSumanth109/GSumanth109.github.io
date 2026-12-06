---
layout: default
title: Blackbox-for-LMV (Automotive Event Recorder) 
permalink: /blackbox-lmv/
---

# Multi-Modal Vehicular Blackbox System

<p class="note"><a href="/projects/">← All projects</a></p>


## Problem Statement & Motivation

Accident analysis and emergency response require more than just video; they need fused, synchronous vehicle telemetry and driver state data. The project aimed to create a cost-effective Blackbox fusing this multi-modal data for robust accident reconstruction and safety flagging.

## Technical Approach & Innovation

This was a successful proof-of-concept integrating embedded hardware with Computer Vision.

* **Multi-Modal Fusion:** Designed a system to fuse simulated vehicle telemetry data (e.g., brake pressure, acceleration) from a **Raspberry Pi Pico** with Computer Vision-derived data (OpenCV-based drowsiness detection). 
* **Custom Data Logger:** Developed a custom **Python script** that handled serial port communication (UART), data parsing, temporal synchronization, and robust, timestamped **CSV logging**. This ensured data integrity necessary for forensic analysis.

<figure><img src="/assets/img/blackbox/blackbox-1.jpg" alt="Prototype: Raspberry Pi Pico with six potentiometers simulating vehicle sensors." loading="lazy"><figcaption>Prototype: Raspberry Pi Pico with six potentiometers simulating vehicle sensors.</figcaption></figure>
<figure><img src="/assets/img/blackbox/blackbox-2.jpg" alt="Live serial output of potentiometer readings and impact level on the PC." loading="lazy"><figcaption>Live serial output of potentiometer readings and impact level on the PC.</figcaption></figure>
<figure><img src="/assets/img/blackbox/blackbox-3.jpg" alt="Time-synchronized Excel log with drowsiness flag and impact severity." loading="lazy"><figcaption>Time-synchronized Excel log with drowsiness flag and impact severity.</figcaption></figure>

## Academic Achievement
Course project; received the top grade (10/10) from the evaluation panel.

---

## Links
* [GitHub Repository (Blackbox-for-LMV)](https://github.com/GSumanth109/Blackbox-for-LMV)
