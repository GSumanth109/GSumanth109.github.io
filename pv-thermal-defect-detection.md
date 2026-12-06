---
layout: default
title: PV Thermal Defect Detection
permalink: /pv-thermal-defect-detection/
---

# PV Thermal Defect Detection

<p class="note"><a href="/projects/">← All projects</a></p>

<figure><img src="/assets/img/pv/work-order.jpg" alt="Work order view: faults ranked by severity." loading="lazy"><figcaption>Work order view: faults ranked by severity.</figcaption></figure>

## Problem

Aerial thermal surveys are standard in solar O&M, but review is still a person scrolling through thousands of near-identical frames. This pipeline does the first pass: it finds every module, classifies the anomaly, assigns a severity, and prices the energy at risk.

## Approach

* **Outputs:** a worst-first `work_order.csv`, a full `findings.csv`, an HTML report and annotated frames. Each row carries GPS (from EXIF when present), severity, expected power loss, annual kWh/USD at risk and a recommended action.
* **Interfaces:** a local web UI (filter, search, sort, page through annotated frames) and a CLI for batch runs. Inference runs in-process, so survey imagery never leaves the machine.
* **Data:** trained on the Raptor Maps InfraredSolarModules dataset (20,000 IR module images, 12 classes), evaluated on a held-out stratified test split of 3,001 images.

<figure><img src="/assets/img/pv/frames.jpg" alt="Frame review with annotated detections." loading="lazy"><figcaption>Frame review with annotated detections.</figcaption></figure>

<figure><img src="/assets/img/pv/annotated.jpg" alt="Severity-coloured boxes: red critical, orange major, yellow minor, grey info." loading="lazy"><figcaption>Severity-coloured boxes: red critical, orange major, yellow minor, grey info.</figcaption></figure>

## Results

| Metric | ResNet-18 (default) | SmallCNN |
|---|---|---|
| Fault recall | 92.2% | 94.1% |
| Fault precision | 96.1% | 85.7% |
| Review reduction | 52.0% | 45.1% |
| Macro-F1 (12 classes) | 0.687 | 0.622 |
| Severity-tier accuracy | 0.858 | 0.795 |

Most confusions are within a severity tier (for example `Cell` vs `Cell-Multi`), so modules still land in the right dispatch queue.

<figure><img src="/assets/img/pv/confusion.jpg" alt="Confusion matrix on the held-out test split." loading="lazy"><figcaption>Confusion matrix on the held-out test split.</figcaption></figure>

## Links
* [GitHub Repository](https://github.com/GSumanth109/pv-thermal-defect-detection)
