# Nexus Compression & Recovery Studio

**Version 2.7.1**

Compress supported language models into low-bit factor representations, then use recovery training to assess how much language quality can be restored.

**[Try in your browser](https://rdunbar01.github.io/Nexus-Little-Bit-Compression-Recovery-/Nexus_Compression_Recovery_Studio_v2_7_Browser.html)** · [Download the desktop components](https://github.com/RDunbar01/Nexus-Little-Bit-Compression-Recovery-/tree/main/releases/2.7.1) · [README](https://github.com/RDunbar01/Nexus-Little-Bit-Compression-Recovery-/blob/main/README.md)

Open the trial to inspect the interface and choose **Check WebGPU adapter**. No Python installation is needed. The aim is a quick first look; loading a model or completing a workload depends on the inputs and device.

Native package 2.7.1; browser edition 2.7.1.

## What it does

- Low-bit factor compression with local model and corpus inputs.
- Teacher-guided recovery controls and evaluation of supported models.
- Separate browser WebGPU and installed PyTorch workflows.
- Progress, timing and diagnostic records for comparing recovery runs.

## Engineering contribution

An independent implementation of a compression-and-recovery workflow that makes low-bit model experiments accessible through a local graphical interface. The Nexus recovery curriculum extends the workflow rather than reproducing an official Samsung product.

## Why a single HTML file?

The browser edition packages its interface, JavaScript, CSS and WGSL kernels in one HTML file. This makes online trials easy to open, link to and inspect without a build step or runtime CDN. The file contains the browser engine, not model weights or the native PyTorch backend.

Use a compatible WebGPU browser over HTTPS. Runtime network requests, native hardware monitoring and local-server bridges are disabled. Actual training or evaluation requires supported inputs. The native PyTorch backend requires the full download.

[Current requirements, installation and limits](https://github.com/RDunbar01/Nexus-Little-Bit-Compression-Recovery-/wiki/Home)

## Use and attribution

Rich Dunbar / Nexus Emerging Technology. Personal use and internal commercial testing and evaluation are permitted for Nexus-owned material. Distribution, modification, production deployment and other commercial use require express written consent. Third-party licenses and previously granted rights remain unchanged. [license](https://github.com/RDunbar01/Nexus-Little-Bit-Compression-Recovery-/blob/main/LICENSE) · [evaluation permission (English)](https://github.com/RDunbar01/Nexus-Little-Bit-Compression-Recovery-/blob/main/COMMERCIAL_EVALUATION_PERMISSION.md).

---

## Historical documentation below: not current release guidance

**The original text below is retained as earlier project documentation. Its version, installation, runtime, license and performance claims are historical, not statements about 2.7.1. Previously granted license rights and upstream licenses, credits and notices remain preserved.**


# Welcome to NEXUS LittleBit Compression & Recovery
### Compact models. Teacher-guided recovery. Practical embedded AI.

**Developed by Rich Dunbar using AI-assisted coding and an iterative build–measure–learn process.**

NEXUS LittleBit Compression & Recovery explores how ultra-low-bit model compression and additional training can make small language models more practical for interactive HTML dashboards and offline applications.

## 🌐 Available languages

The project documentation is available in:

- **English**
- **日本語 — Japanese**
- **한국어 — Korean**
- **Français — French**

Each version covers the project motivation, recovery approach, reported results, limitations and research credits. Select your preferred language from the wiki’s page list.

## 💡 Why this project exists

I wanted to embed genuine language-model assistance into interactive dashboards combining ideas from Power BI and Excel, with the aim of making advanced features easier to learn and use.

The intended assistant would help users understand heat maps, burn-up and burn-down charts, Gantt charts, change management, lessons learned, risks, mitigation categories and archived information.

The challenge is fitting useful intelligence into a compact application. This project investigates compression, recovery and specialization as parts of that workflow.

## 🧠 The approach

```mermaid
flowchart LR
    A["SmolLM2 Q8"] --> B["LittleBit-inspired compression"]
    B --> C["Teacher-guided recovery"]
    C --> D["Controlled evaluation"]
    D --> E["Application-specific specialization"]

    style B fill:#312e81,stroke:#a5b4fc,color:#ffffff
    style C fill:#164e63,stroke:#22d3ee,color:#ffffff
    style D fill:#14532d,stroke:#4ade80,color:#ffffff
```

The recovery application uses my custom web-based inference engine and WebGPU workflow without requiring llama.cpp in its execution path.

## 📊 Progress at a glance

| Item | Status |
|---|---|
| Previously inspected Q8 file | 144,811,360 bytes |
| Previously inspected compressed checkpoint | 13,664,928 bytes |
| Reduction for that file pair | **90.56%** |
| Recovery progress reported by the developer | **Over 3,000,000 → approximately 284 perplexity** |
| Reported recovery training | **Approximately 4 million token exposures** |
| Reported hardware | **Radeon RX 7900 XT · Windows 11** |

The inspected size example has not been established as the same checkpoint used for the later perplexity report. Those reported recovery scores require a matched evaluation before drawing conclusions about equivalence to the original model.

## 🔬 What the documentation explains

- Why I developed the project
- AI-assisted coding and build–measure–learn development
- Sub-1-bit representations and effective file size
- Knowledge distillation and recovery training
- Curated recovery corpora
- Future institutional and dashboard specialization
- Evaluation requirements and current limitations
- LittleBit and SmolLM2 research foundations

## 🎯 The next research goal

Test whether a recovered, specialized compressed model can outperform the original unspecialized model on clearly defined institutional and dashboard tasks.

**This is a research objective, not an established result.**

## 🙏 Built on existing research

- [LittleBit — Samsung Research](https://arxiv.org/abs/2506.13771)
- [SmolLM2 — Hugging Face](https://arxiv.org/abs/2502.02737)

Credit for the original methods and base model remains with their creators. NEXUS explores its own implementation, integration and application-focused training workflow.

---

**Build something testable. Measure what it does. Learn from the evidence. Repeat.**

*Rich Dunbar · NEXUS Emerging Technology*