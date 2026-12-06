---
layout: default
title: Home
permalink: /
---

<h1>Sumanth Gopisetty</h1>
<p class="lead">Robotics &amp; ML engineer working on perception, learning-based control, and edge deployment.</p>

I build perception and control systems that run on real robots: from low-latency PyTorch inference (60 FPS at 16 ms) to onboard stacks on embedded GPUs. I'm finishing a B.Tech in Electronics & Communication at SRMIST, and I'm currently a research intern at the Robotics Research Center, IIIT Hyderabad. I'm also a PyTorch contributor, with 6 merged PRs across TorchInductor, TorchDynamo, DTensor and the CUDA runtime.

<div class="links">
  <a class="btn primary" href="https://drive.google.com/file/d/1xzjWcnPync3X8i_5z7qqs2_yWPl_x4z4/view?usp=sharing">Resume (PDF)</a>
  <a class="btn" href="/projects/">Projects</a>
  <a class="btn" href="https://github.com/GSumanth109">GitHub</a>
  <a class="btn" href="https://www.linkedin.com/in/sumanth-gopisetty-392176182">LinkedIn</a>
  <a class="btn" href="mailto:sumanth.gopisetty109@gmail.com">Email</a>
</div>

## Experience

<ul class="tl">
  <li>
    <div class="when">2026 – Present</div>
    <div class="what"><b>Research Intern, Robotics Research Center, IIIT Hyderabad</b>
    <span>Advisor: Dr. Spandan Roy. Onboard perception, grasping and learning-based control for aerial manipulation on embedded GPUs, from simulation through real flights. Project details are under NDA.</span></div>
  </li>
  <li>
    <div class="when">Fall 2025</div>
    <div class="what"><b>Undergraduate Researcher, Sawada Lab, Waseda University</b>
    <span>Co-author on a biomimetic robotic finger (ICRA 2027, under review). Built a low-latency pose-tracking runtime for closed-loop soft-robot control and an actuator benchmarking suite.</span></div>
  </li>
</ul>

## Publication

“HF3M Finger: High-Fidelity Monolithic Multi-Material FDM of a Biomimetic Robotic Finger.” *IEEE International Conference on Robotics and Automation (ICRA)*, 2027. Co-author, under review.

## Open source

**PyTorch**: 6 merged PRs across TorchInductor, TorchDynamo, DTensor and CUDA Runtime.

* Fixed CUDA stream pointer extraction for generic `torch.Stream` in TorchDynamo, resolving CUDA-kernel segfaults; cherry-picked onto `release/2.12`. [PR #180623](https://github.com/pytorch/pytorch/pull/180623)
* Fixed bitcast semantics in the `view_copy` decomposition, resolving eager vs. `torch.compile` shape mismatches. [PR #171442](https://github.com/pytorch/pytorch/pull/171442)

## Education

<ul class="tl">
  <li><div class="when">2022 – 2026</div><div class="what"><b>SRM Institute of Science and Technology, Chennai</b><span>B.Tech, Electronics & Communication Engineering. CGPA 9.05/10</span></div></li>
  <li><div class="when">Fall 2025</div><div class="what"><b>Waseda University, Tokyo</b><span>Exchange, School of Fundamental Science and Engineering. CGPA 3.54/4.0</span></div></li>
</ul>

## Skills

**Robot learning:** RL (PPO), learned MPC, sim-to-real, learned grasping, open-vocab detection & segmentation
**Robotics & deployment:** ROS 2, PX4, Isaac Lab, Gazebo, VIO, calibration, PyTorch, TensorRT, CUDA, Jetson
**Languages & tools:** Python, C/C++, MATLAB, Linux, Git, Docker, OpenCV, LaTeX
{: .skills}
