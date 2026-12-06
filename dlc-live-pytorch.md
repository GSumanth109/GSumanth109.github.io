---
layout: default
title: DLC-Live-PyTorch (Real-Time Pose Estimation)
permalink: /dlc-live-pytorch/
---

# Real-Time, Low-Latency Pose Estimation (DLC-Live-PyTorch)

<p class="note"><a href="/projects/">← All projects</a></p>

<figure><img src="/assets/img/dlc/demo.gif" alt="Real-time pose tracking demo." loading="lazy"><figcaption>Real-time pose tracking demo.</figcaption></figure>

## Problem Statement & Motivation

The widely used markerless pose estimation tool, DeepLabCut (DLC), typically operates at only $\approx$15 FPS in real-time in its TensorFlow deployment due to computational intensity. This is insufficient for capturing high-speed biological or robotic motion, restricting its utility for real-time applications and closed-loop control systems.

## Technical Approach & Innovation

This project delivers a custom PyTorch-based DLC inference pipeline optimized for minimal latency and maximum throughput, achieving performance **4X faster** than the baseline.

* **Low-Latency Inference:** Achieved a sustained **16ms latency** by enforcing a **batch size of 1** and leveraging **FP16 precision** on NVIDIA CUDA architecture.
* **High-Throughput Stability:** Developed a custom **Hotswap Memory Manager** that actively monitors RAM usage and automatically clears redundant objects/swaps model weights. This ensured system stability and sustained performance at high frame rates, overcoming a major challenge in continuous real-time execution.
* **Performance Metric:** Sustained **60 FPS** at 640x480 resolution (ResNet-50 backbone). 

## System Integration

The system was architected using multi-process threads to isolate CPU-bound tasks (e.g., frame acquisition, visualization) from the dedicated GPU inference process, preventing bottlenecks and maximizing GPU utilization.

---

## Links
* [GitHub Repository (DLC-Live-Pytorch)](https://github.com/GSumanth109/DLC-Live-Pytorch-)
