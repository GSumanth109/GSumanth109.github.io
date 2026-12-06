---
layout: default
title: Object Tracking with Angle and Distance
permalink: /object-tracking/
---

# Object Tracking with Angle and Distance

<p class="note"><a href="/projects/">← All projects</a></p>

<figure><div class="ph">[ placeholder: demo image / GIF ]</div><figcaption>Output images are not in the repo (original camera hardware unavailable). Replace with your own capture.</figcaption></figure>

## Problem

Standard 2D detection is not enough for robotics, which needs spatial data: how far away something is and at what angle. The challenge is turning a monocular model's relative depth into stable absolute distance.

## Approach

This is a proof of concept combining **MediaPipe** face detection with **Depth Anything V2**.

* **Distance:** a smoothed exponential mapping from raw depth values to metres, fitted on observed data. The pipeline logs raw depth against known distance to support curve fitting.
* **Angle:** horizontal and vertical angles from the face centre relative to the camera centre.
* **Inputs:** IP camera or USB webcam.
* **Performance:** 20-25 FPS at 1080p on an RTX 4070 Ti Super; CPU-only is too slow for real-time.

## Links
* [GitHub Repository](https://github.com/GSumanth109/object-tracking-with-angle-and-distance)
