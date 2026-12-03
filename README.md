# OpenGut: An Open-Source Platform for Gut–Computer Interaction Research

OpenGut is an open-source platform designed to enable research at the intersection of human-computer interaction (HCI), physiology, and interoception. It provides a complete end-to-end system for sensing, analyzing, and interacting with gut activity through a wearable device, software interface, and extensible documentation.

## 🚀 Motivation
The gut plays a critical role in human physiology and cognition through the gut–brain axis. Despite growing interest in gut-based interaction, existing tools are fragmented, application-specific, and lack accessibility. OpenGut addresses this gap by providing a unified, reproducible, and extensible platform for researchers and developers.

## 🧩 System Overview
OpenGut consists of three main components:

### 1. Wearable Hardware
- Custom PCB based on Nordic nRF52840
- Dual-microphone setup (body-facing + ambient) for gut sound capture
- MicroSD storage for long-term recording
- Plug-and-play support for audio and haptic actuators
- Designed as a belt-worn system for continuous, real-world use

### 2. Software Interface (GUI)
- Real-time audio visualization (waveforms + spectrograms)
- Annotation tools for gut signal analysis
- Noise suppression and filtering pipelines
- Configurable recording and playback parameters

### 3. Documentation & Open Resources
- Hardware design files (PCB, enclosure)
- Firmware and software codebase
- Step-by-step setup and usage guides
- Modular design for easy customization and extension

## ⚙️ Supported Modes
OpenGut supports multiple modes of operation:

- **Logger Mode**: Long-term gut sound recording
- **Playback Mode**: Audio/haptic rendering of gut signals
- **Real-time Loopback Mode**: Live sensing and feedback

## 📊 Validation
OpenGut has been technically evaluated for:
- Signal quality (high correlation with medical-grade stethoscopes)
- Longitudinal gut activity tracking
- 24-hour recording capability with low power consumption

## 💡 Applications
- Interoception research and bodily awareness
- Mental and emotional state sensing
- Health monitoring and digestion studies
- Interactive media and immersive experiences
- Biofeedback and wearable computing

## 🔓 License
- Software, Firmware: [MIT License](https://spdx.org/licenses/MIT.html)
- Hardware design: [CERN-OHL-P License](https://spdx.org/licenses/CERN-OHL-P-2.0.html)


## Research Publications
We published our project as a research paper.
It would be appreciated if you cite our work!
```
@inproceedings{10.1145/3830398.3830700,
author = {Mysan, Muftee and Ramesh, Soundarya and Cleveland, Peter and Hajika, Ryo and Nguyen, Mia Huong and Huber, Jochen and Obrist, Marianna and Nanayakkara, Suranga},
title = {OpenGut: An Open-Source Platform for Gut-Computer Interaction Research},
year = {2026},
isbn = {9798400728563},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3830398.3830700},
doi = {10.1145/3830398.3830700},
booktitle = {Proceedings of the 39th Annual ACM Symposium on User Interface Software and Technology},
articleno = {229},
numpages = {9},
keywords = {Gut-computer interaction, open-source platform, bowel sounds},
location = {Detroit, Michigan, USA},
series = {UIST '26}
}
```

## 🤝 Contributions
We welcome contributions from researchers, engineers, and designers interested in advancing gut-based interaction systems.

