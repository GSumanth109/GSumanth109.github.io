---
layout: default
title: Intelligent SDR Signal Analyzer
permalink: /intelligent-sdr/
---

# Intelligent SDR Signal Analyzer

<p class="note"><a href="/projects/">← All projects</a></p>

<p class="lead">A software-defined radio pipeline for real-time FM analysis, adaptive noise profiling and live Japanese-to-English translation. Built as a research project for a Signal Analysis course at Waseda University.</p>

<figure><img src="/assets/img/sdr/architecture.jpg" alt="System architecture: RF capture to AI output over ZeroMQ." loading="lazy"><figcaption>System architecture: RF capture to AI output over ZeroMQ.</figcaption></figure>

## Approach

* **Intelligent scanning:** detects active emitters across the FM band (76.0 to 95.5 MHz) using Welch's method for power spectral density.
* **Custom GNU Radio OOT blocks:** a signal analyzer computing SNR and coherency (real-time autocorrelation), and an adaptive noise profiler that tracks the noise floor to set squelch dynamically.
* **Live translation:** offline Vosk speech-to-text for Japanese, then a multi-threaded translation pipeline for English subtitles.
* **Hardware:** RTL-SDR V4 at 1.92 MSps, with a Python/Tkinter dashboard subscribing to ZeroMQ streams.

<figure><img src="/assets/img/sdr/flowgraph.jpg" alt="DSP flowgraph in GNU Radio Companion." loading="lazy"><figcaption>DSP flowgraph in GNU Radio Companion.</figcaption></figure>

<figure><img src="/assets/img/sdr/dashboard.jpg" alt="Dashboard with live SNR/coherency plots, squelch tuning and emitter selection." loading="lazy"><figcaption>Dashboard with live SNR/coherency plots, squelch tuning and emitter selection.</figcaption></figure>

<figure><img src="/assets/img/sdr/transcription.jpg" alt="Transcribed Japanese (white) with real-time English translation (green)." loading="lazy"><figcaption>Transcribed Japanese (white) with real-time English translation (green).</figcaption></figure>

## Links
* [GitHub Repository](https://github.com/GSumanth109/Intelligent-SDR-Signal-Analyzer)
