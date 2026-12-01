# v3-Wearable-Edge-AI-Voice-Assistant

<!--
  EDITING NOTES (HTML comments like this one don't render on GitHub)
  - Never add: where the device is worn, the target field/industry, or how the workflows are streamlined.
  - Keep full-enclosure photos and shots of the device being worn out of this repo.
  - Sections waiting on your input are commented out below. Fill them in, then remove the comment markers.
  - Only publish numbers you have actually measured.
-->

**A wearable AI device that listens, interprets and speaks back, built on a split edge/host inference pipeline with a desktop dashboard. I designed and built every part of it myself: hardware, firmware, AI and software.**

`Status: Rev 3 prototype` · `Built: Solo` · `Source code: private (see below)`

![Hardware evolution from breadboard to rev 3](assets/hardware-evolution.jpg)

## Overview

The device captures audio and runs it through two AI stages: a **listening model** that interprets what it hears and a **response model** that generates a reply. The wearable speaks the reply through a **directional speaker**, so only the wearer can hear it.

A lightweight model runs on the wearable itself, and the heavier inference runs in a companion desktop app. The app also has a dashboard for reviewing the device's output and running automated workflows built on it.

I built the whole stack: circuit design across four hardware iterations, embedded firmware, the wireless link, the AI pipeline and the desktop software.

<!--
## Demo

Film the device on a desk, NOT worn, using generic speech unrelated to the target field.
Show: power on → connect → speak → response spoken back + output appearing in the dashboard. 60–90 s, unlisted YouTube is fine.

▶️ **[Demo video](link)**: live audio in, spoken response out, output in the desktop dashboard.
-->

## System architecture

```mermaid
flowchart LR
    subgraph W["Wearable (rev 3)"]
        MIC["Audio input"] --> MCU["STM32 MCU<br/>on-device light model"]
        CAM["Camera<br/>(planned)"] -.-> MCU
        MCU <--> RF["BLE / Wi-Fi radio"]
        MCU --> SPK["Directional speaker<br/>(audible only to the wearer)"]
    end

    subgraph H["Desktop app (NVIDIA Jetson)"]
        L["Listening model"] --> R["Response model"]
        R --> D["Dashboard"]
        D --> WF["Workflow automation<br/>(proprietary)"]
    end

    RF -- "captured input" --> L
    R -- "response" --> RF
```

**Edge/host split:** the wearable runs a lightweight model locally, and the heavy inference runs on the host. That keeps the wearable's compute and power requirements low while the larger models run on GPU hardware.

## Photos

| Rev 0: breadboard, mic audio streamed to a live plot | Rev 1: first custom PCB |
|:---:|:---:|
| ![Rev 0 breadboard and live plot](assets/rev0-breadboard-live-plot.jpg) | ![Rev 1 PCB](assets/rev1-pcb.jpg) |

| Rev 2: two-board design | Rev 2: installed in its 3D-printed housing |
|:---:|:---:|
| ![Rev 2 two-board design](assets/rev2-two-board.jpg) | ![Rev 2 in housing](assets/rev2-in-housing.jpg) |

**Rev 3 (current): STM32 main board and radio board joined by a flex interconnect, front and back**

![Rev 3 front](assets/rev3-flex-front.jpg)
![Rev 3 back](assets/rev3-flex-back.jpg)

<!-- Add a dashboard screenshot filled with dummy data (nothing from the target field):
![Desktop dashboard](assets/dashboard-sanitized.png) -->

## Hardware evolution

| Rev | Build | Main processor | Highlights |
|:---:|---|---|---|
| 0 | Breadboard | ESP32 dev board | Proof of concept: streamed microphone audio from the ESP32 to a live waveform plot in a local web page |
| 1 | Custom PCB | ESP32-S3 (ESP32-S3-MINI-1 module) | First custom board: dual microphones, flex-sensor input, vibration motor for haptic feedback, USB-C and battery power |
| 2 | Custom PCB | ESP32 | Split into two boards linked by a wire harness; first build installed in a 3D-printed wearable housing |
| 3 | Custom PCB | STM32 + dedicated BLE/Wi-Fi radio | Moved to STM32 with a separate radio; a flex interconnect replaced the wire harness; camera integration planned |

<!--
**Key decisions** (fill in, then uncomment. This is the part engineers read most closely.)
- **ESP32 → STM32 + separate radio:** [why: power, peripherals, real-time control, ML support? Use your actual reason]
- **Two-board layout:** [why: size, fit in the form factor, keeping the radio away from the audio path?]
- **Wire harness → flex interconnect:** [what problem the harness caused and what the flex fixed]

**Tools:** [PCB software, e.g. KiCad/Altium] · [firmware toolchain, e.g. STM32CubeIDE] · [board fab/assembly, e.g. JLCPCB]
-->

## Software

- Desktop app that runs on an NVIDIA Jetson
- Listening and response models run on the Jetson; a lightweight model runs on the wearable
- Dashboard for reviewing captured input and model output
- Workflow automation layer (details private)

<!-- - Built with: [languages / frameworks / inference runtime] -->

<!--
## Testing & validation

Only rows you've actually measured. Delete the rest.

| Metric | Result | How it was measured |
|---|---|---|
| End-to-end latency (speech → spoken response) | [x s] | [n trials, method] |
| Wireless link range | [x m] | [conditions] |
| Battery life | [x h] | [usage profile] |
| Successful end-to-end test runs | [x / y] | [test setup] |

**Known limitations:** [Be honest here. It reads as engineering maturity, not weakness.]
-->

## What's not in this repo

This repository documents the engineering and shows the system working. It is **not** a reproducible implementation. Source code, firmware, schematics and board files, model details, the target application, and the workflow logic are intentionally withheld.

Demonstrations and a deeper technical walkthrough are available to hiring teams on request.

## Roadmap

- [ ] Camera integration on rev 3

---

© 2026 gacorica88. All rights reserved.
This repository is public for portfolio and review purposes only. No license is granted to copy, modify, manufacture, or distribute the design. Further technical detail is available to reviewers on request.
