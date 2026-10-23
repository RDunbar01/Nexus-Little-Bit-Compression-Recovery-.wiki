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


# NEXUS LittleBit Compression & Recovery
### Compact intelligence for interactive dashboards and offline systems

> **Developed by Rich Dunbar through AI-assisted coding and iterative build–measure–learn development.**  
> This project explores how extreme model compression, a custom inference engine and teacher-guided recovery can make embedded language-model assistants more practical.

---

## 💡 Why I started this project

One reason I created NEXUS LittleBit Compression & Recovery was to incorporate genuine language-model inference into virtual assistants embedded in interactive HTML dashboards.

My dashboard work combines ideas from Power BI and Excel, with the aim of making advanced capabilities easier to discover and use. I wanted an assistant that could explain the interface, help users understand its features and guide them through tasks such as:

- Reading heat maps.
- Interpreting burn-up and burn-down charts.
- Using Gantt charts and schedules.
- Working through change management.
- Capturing and reviewing lessons learned.
- Understanding risks and mitigation categories.
- Navigating archived information.

The goal is an assistant that can help users learn the dashboard while they use it.

A conventional language model can be too large for the compact, self-contained distribution I wanted. That led me to investigate whether a small model could be compressed substantially and then recover useful capability through additional training.

**The intended outcome is a smaller assistant that remains useful within a focused application.**

---

## 🧠 The approach: compress, recover, specialize

```mermaid
flowchart LR
    A["SmolLM2-135M<br/>Q8 starting model"] --> B["LittleBit-inspired<br/>sub-1-bit representation"]
    B --> C["Teacher-guided recovery"]
    C --> D["Held-out evaluation"]
    D --> E["Institutional specialization"]
    E --> F["Dashboard or offline assistant"]

    T["Frozen teacher model"] --> C
    K["Curated recovery corpora"] --> C
    I["Approved institutional corpus"] --> E

    style B fill:#312e81,stroke:#a5b4fc,color:#ffffff
    style C fill:#164e63,stroke:#22d3ee,color:#ffffff
    style D fill:#14532d,stroke:#4ade80,color:#ffffff
    style F fill:#123456,stroke:#38bdf8,color:#ffffff
```

### Compression changes the starting point

Extreme compression can severely damage a model's predictions. Recovery training then attempts to improve the compressed model within the constraints of its smaller representation.

The target is a **sub-1-bit effective representation**, rather than a conventional Q8, Q4 or Q2 tensor format.

A description such as “Q0.89” should be treated as a project label or nominal effective-bit-rate description, not a standardized GGUF quantization type. Effective bits per parameter must be calculated for the actual checkpoint and must state whether metadata, scales, embeddings and other overhead are included.

### A previously inspected size example

| Artifact | File size |
|---|---:|
| Original Q8 GGUF | 144,811,360 bytes |
| Previously inspected compressed checkpoint | 13,664,928 bytes |
| File-size reduction | **90.56%** |
| Relative size | **About 10.60× smaller** |

For that specific compressed file, the whole-file effective rate is approximately **0.81 bits per parameter**, using 134,515,008 dense-equivalent model parameters.

This historical checkpoint is a size example. It has not been established as the identical file used for the later reported 284-perplexity result.

---

## 🔧 My custom WebGPU recovery workflow

For this work, I use my custom web-based inference engine and WebGPU workflow without requiring llama.cpp in the recovery application's execution path.

My reported training setup is:

- **Windows 11**
- **AMD Radeon RX 7900 XT**
- **Custom browser-based inference and recovery code**
- **WebGPU acceleration**
- **A compressed SmolLM2 student and a teacher model**

This brings compression experiments, model evaluation and recovery into the browser-based tooling I have been developing.

### Teacher–student recovery, explained accurately

The inspected recovery implementation combines teacher-guided learning with language-model training objectives, including:

- Matching the teacher's output distribution.
- Matching selected hidden representations.
- Learning to predict target tokens.

The appropriate terms are **knowledge distillation** and **quantization-aware recovery training**.

Teacher–student learning does not automatically mean reinforcement learning. The inspected recovery path does not implement a reward-driven policy objective, so I do not describe that path as RL.

---

## 📉 Recovery progress reported so far

After approximately **4 million training-token exposures** on my Radeon setup, I observed perplexity improve from **over 3 million to approximately 284**.

| Stage | Reported perplexity |
|---|---:|
| After initial extreme compression | **Over 3,000,000** |
| After the reported recovery training | **Approximately 284** |

These are my reported development observations. They provide motivation to continue the recovery work, but a controlled before-and-after comparison is needed to quantify the improvement rigorously.

A valid comparison must use:

- The same held-out text.
- The same tokenizer.
- The same context and token positions.
- The same scoring and masking rules.
- Identified model checkpoints and evaluation settings.

**A lower perplexity indicates better prediction on the evaluated data. It does not, by itself, establish that the recovered model matches the original model's broader ability.**

The next evaluation goal is to compare the original Q8 model and recovered model under identical conditions, then test actual dashboard tasks.

This recovery experiment is separate from the newer randomly initialized student-model experiment.

---

## 📚 Why curated corpora matter

My approach includes preparing compact, targeted recovery corpora informed by the kinds of material used in the original model's training, together with Nexus-specific content.

The idea resembles concise study notes: emphasize important concepts, language patterns and relevant examples in a manageable training collection.

That analogy describes the curriculum strategy. A condensed corpus cannot be assumed to reproduce all the knowledge or diversity of the original training data.

Useful recovery material needs:

- Clear, accurate examples.
- Enough language and topic diversity.
- Deduplication and consistent formatting.
- Coverage of the intended application.
- Separate development and test material.
- Source and licensing records.

AI-assisted corpus generation can help prepare examples, but generated material still needs review. Repeated errors or unsupported claims can become training targets.

The official SmolLM2-135M model was pretrained on **2 trillion tokens**. My recovery run is a much smaller adaptation process, not a recreation of that original pretraining effort.

---

## 🏛️ Future direction: institutional knowledge in the weights

My next interest is extending the teacher–student approach beyond recovering general ability.

I want to train on a new corpus of approved institutional information so that the model learns relevant concepts and behaviors in its weights. Potential topics include the organization's terminology, workflows, dashboard functions, risk categories, change processes and lessons learned.

The ambition is to create a compact assistant that performs especially well in its intended environment.

### The goal is more than compression

**I want to test whether the specialized compressed model can outperform the original, unspecialized model on clearly defined institutional and dashboard tasks.**

That is a research goal. It has not yet been demonstrated.

A useful evaluation would compare:

| Model | What the comparison reveals |
|---|---|
| Original Q8 model | Starting capability |
| Recovered compressed model | Recovery after compression |
| Institutionally trained compressed model | Benefit of specialization |
| Institutionally trained Q8 model | Whether gains come from the curriculum, compression approach or both |

Success should be measured using unseen tasks, correct tool use, factual accuracy, instruction following and retention of useful general capabilities.

### Weights and retrieval have different roles

Training can influence what the model knows and how it behaves, but weights are not an exact, reliably editable database.

For changing records, authoritative facts and information that must be quoted accurately, retrieval can remain valuable alongside trained domain knowledge.

Institutional training also requires appropriate permissions, privacy review and protection against memorizing sensitive material. Offline execution alone does not establish compliance or eliminate data risk.

---

## 🔁 Build–measure–learn remains the method

```mermaid
flowchart TD
    A["Build a compression or recovery change"] --> B["Measure size, loss and behavior"]
    B --> C["Inspect screenshots and diagnostics"]
    C --> D["Learn from failures and feedback"]
    D --> E["Refine code or curriculum"]
    E --> A
    B --> F["Preserve checkpoints and reproducible results"]

    style A fill:#123456,stroke:#38bdf8,color:#ffffff
    style B fill:#164e63,stroke:#22d3ee,color:#ffffff
    style D fill:#312e81,stroke:#a5b4fc,color:#ffffff
    style F fill:#14532d,stroke:#4ade80,color:#ffffff
```

AI-assisted coding helps me implement and revise experiments. Screenshots, diagnostic logs, checkpoint comparisons and user feedback determine what the next iteration should address.

The working MVP is a foundation for further testing. Continued development must improve both the model and the surrounding application: reliability, clear controls, useful diagnostics and a workflow people can understand.

---

## 🙏 Research foundations and attribution

### LittleBit

**Banseok Lee, Dongkyu Kim, Youngcheon You and Youngmin Kim · Samsung Research · NeurIPS 2025**

[LittleBit: Ultra Low-Bit Quantization via Latent Factorization](https://arxiv.org/abs/2506.13771)

LittleBit provides the research foundation for latent-factor ultra-low-bit quantization and teacher-guided recovery. Its recovery method includes knowledge distillation using output-distribution and hidden-representation matching.

NEXUS is a **LittleBit-inspired implementation and application workflow**. Its custom browser engine, Q8-teacher setup and application-focused curriculum should be documented as implementation choices, with differences from the original research made explicit.

### SmolLM2

**Hugging Face SmolLM team**

[SmolLM2: When Smol Goes Big](https://arxiv.org/abs/2502.02737)  
[Official SmolLM2-135M model card](https://huggingface.co/HuggingFaceTB/SmolLM2-135M)

SmolLM2 supplies the original model architecture and pretrained capabilities being compressed and adapted. Credit for that base model remains with its creators.

Applicable model, paper and code licenses must be respected separately.

---

### The research question

**How much useful intelligence can be retained, recovered and specialized in a model small enough to become a practical part of an interactive application?**

*Rich Dunbar · NEXUS Emerging Technology*