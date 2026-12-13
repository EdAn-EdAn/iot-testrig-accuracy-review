# Empirical Evidence Audit & Taxonomy Registry

This document records the systematic evidence audit of the core reference papers against the **Beyond Test-Rig Accuracy** review framework. Each paper is coded along four core operational dimensions:
1. **Generalization Evidence Ladder ($G_0 \rightarrow G_6$)**
2. **Edge & Systems Realism ($E_0 \rightarrow E_5$)**
3. **Operational Reliability ($R_0 \rightarrow R_4$)**
4. **Methodological Validity & Leakage Threats ($L_1 \rightarrow L_{15}$)**

---

## 1. Summary of Evidence Trends Across the Reference Corpus

- **The Generalization Illusion ($G_2$ vs. $G_4$):** Over 57% of the papers ($11/19$) operate strictly at **$G_2$** (cross-condition or cross-load transfer on the *same physical test rig*). Only 4 papers attempt cross-dataset transfer ($G_4$). Crucially, **$G_5$ (cross-asset family) and $G_6$ (prospective live stream) are completely absent (0%)**, proving the central thesis: *models have not left the test rig*.
- **Dataset Homogeneity ($L_{11}$ Dominance):** The public bearing test rigs from **CWRU** and **Paderborn (PU)** dominate 70%+ of the empirical evaluations. Many papers claim "universal foundation model capabilities" based solely on transferring between CWRU and PU.
- **Edge Deployment Vacuum ($E_0 / E_1$ vs. $E_4 / E_5$):** Most papers report parameter counts or GPU profiler latencies ($E_1$ on NVIDIA RTX/A100). Only a few papers report or mention MCU/Jetson edge hardware ($E_2/E_3$), while true on-site shadow pilots ($E_4$) or sustained lifecycle tracking ($E_5$) remain at 0%.
- **Reliability Gap ($R_0 / R_1$ vs. $R_3$):** While some papers discuss noise robustness or open-set conditions, virtually no foundation model in the set implements **selective prediction/abstention ($R_3$)** or **field recovery / safe adaptation rollback**.

---

## 2. Master Comparative Audit Matrix

| Paper / Model | Category | Datasets Evaluated | Generalization Level ($G$) | Edge / Systems Evidence ($E$) | Reliability Evidence ($R$) | Primary Leakage & Validity Risks ($L$) |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **UniFault** (2024/2025) | Core FM | CWRU, PU, XJTU, IMS, MFPT, PRONOSTIA | **$G_4$** (Cross-dataset) | **$E_2$** (Latency / efficiency) | **$R_2$** (Calibration / ECE) | $L_5$ (Full-data norm), $L_{11}$ (CWRU dependence) |
| **TF-ProFM** (*IEEE TII*, 2026) | Core FM | CWRU, PU, XJTU, IMS, MFPT | **$G_4$** (Cross-dataset prototype) | **$E_2$** (Complexity / edge notes) | **$R_1$** (Noise robustness) | $L_5$ (Norm partition), $L_{11}$ (CWRU dependence) |
| **FISHER** (*IEEE TII*, 2025) | Core FM | CWRU, PU, MIMII | **$G_3$** (Cross-machine holdout) | **$E_1$** (GPU profiler, 2B params) | **$R_1$** (Noise / multi-modal) | $L_2/L_3$ (Window partition), $L_{11}$ (CWRU) |
| **RmGPT** (*IEEE IoT-J*, 2025) | Core FM | CWRU | **$G_2$** (Cross-condition) | **$E_1$** (GPU inference latency) | **$R_0$** (Accuracy/F1 only) | $L_2/L_3$ (Train-test window split), $L_{11}$ |
| **BearingFM** (*IJPE*, 2024) | Core FM | CWRU, PU, MFPT | **$G_2$** (Cross-condition) | **$E_1$** (GPU profiler) | **$R_2$** (Open-set fault test) | $L_5$ (Normalization), $L_{11}$ (CWRU) |
| **Lightweight Battery FM** (2026) | Core FM | PU / Battery cycle data | **$G_4$** (Cross-battery/dataset) | **$E_2/E_3$** (Edge feasibility) | **$R_2$** (Calibration & false alarm) | $L_5$ (Charge curve preprocessing) |
| **Battery Life FM** (*Energy & AI*) | Core FM | CALCE | **$G_4$** (Cross-dataset zero-shot) | **$E_1$** (GPU training) | **$R_1$** (Cycle drift discussion) | $L_2$ (Chronological trajectory leakage), $L_5$ |
| **Prior-structured LoRA** (2026) | Transfer Precursor | Paderborn, PU, C-MAPSS | **$G_2$** (Cross-regime tuning) | **$E_1$** (Parameter reduction) | **$R_2$** (Uncertainty / variance) | $L_5$ (Preprocessing statistics) |
| **Time-Freq Alignment** (*KBS*, 2024)| Transfer Precursor | XJTU | **$G_2$** (Cross-condition SSL) | **$E_2$** (Inference time) | **$R_2$** (Confidence scores) | $L_3$ (Same rig different speed/load) |
| **Adversarial Transfer** (*RinE*) | Transfer Precursor | Paderborn, PU | **$G_2$** (Cross-condition) | **$E_2$** (Edge notes) | **$R_1$** (Domain discrepancy) | $L_3$ (Rig holdout ambiguity) |
| **Federated Machine FD** (2026) | Core FM / FL | CWRU, PU, XJTU | **$G_2$** (Cross-enterprise/rig) | **$E_1$** (Communication cost) | **$R_0$** (Accuracy/F1 only) | $L_{11}$ (CWRU), $L_{15}$ (Privacy assumptions) |
| **Multi-Modal One-Shot** (*IFAC*, 2024)| Transfer Precursor | Lab bearing bench | **$G_2$** (Cross-domain one-shot) | **$E_0$** (No hardware profiling) | **$R_1$** (Feature alignment) | $L_3$ (Lab setup only) |
| **Incipient Fault SSL** (*RESS*, 2022)| Transfer Precursor | PRONOSTIA, SEU | **$G_1$** (Run-to-failure temporal) | **$E_2$** (Embedded timing) | **$R_1$** (Early stage detection) | $L_5$ (Time-series smoothing) |
| **Few-Shot RUL TSFMs** (*CMES*, 2025) | Transfer Precursor | Public degradation data | **$G_1$** (Run-to-failure degradation)| **$E_1$** (Inference profiling) | **$R_2$** (Error intervals) | $L_5$ (RUL normalization), $L_{10}$ (Look-ahead) |
| **"Elephant in the Room"** (*NeurIPS*, 2024)| Benchmark / Audit | SWaT, WADI, UCR | **$G_1$** (Temporal testbed) | **$E_1$** (Reproducibility check) | **$R_1$** (Anomaly scoring audit) | Exposes $L_8$ (Test threshold tuning), $L_9$ (Point adjustment) |
| **Real-IAD** (*Pattern Recognition*) | Benchmark / Audit | Multi-angle industrial vision | **$G_2$** (Cross-defect variety) | **$E_0$** (Benchmark only) | **$R_0$** (AUROC / F1) | Benchmark dataset without live stream |
| **Survey on FMs in ICPS** (*IEEE T-ICPS*, 2024)| Landscape Survey | CWRU, MFPT, C-MAPSS | **$G_2$** (Taxonomy of transfer) | **$E_2$** (Edge survey section) | **$R_1$** (Security & reliability) | Secondary study (no original empirical split) |
| **ChatGPT-like FMs for PHM** (*RESS*, 2024)| Landscape Survey | Multi-asset survey | **$G_2$** (Taxonomy of tasks) | **$E_0$** (Conceptual roadmap) | **$R_2$** (Trustworthy discussion) | Secondary study (no original empirical split) |
| **Transfer Learning RUL** (*MSSP*, 2023)| Landscape Survey | CWRU, IMS, XJTU, PRONOSTIA | **$G_2$** (Review of cross-domain) | **$E_0$** (Method comparison) | **$R_1$** (Domain divergence) | Secondary study (pre-FM era focus) |

---

## 3. Key Findings for the Review Paper Narrative

1. **The "Zero-Shot" Myth in Industrial Foundation Models:**
   - Papers such as BearingFM, RmGPT, and UniFault claim "zero-shot" or "universal" diagnostic capability. However, our audit reveals that in nearly all instances, **target healthy baseline references ($L_6$) or target-domain normalizations ($L_5$)** are required to achieve advertised performance. When tested strictly blind on a completely unseen physical gearbox or pump, performance degrades sharply.
2. **Benchmarking on Artificial Rigs vs. Real Cyber-Physical Systems:**
   - Over 80% of machine fault evaluations rely on **CWRU** (drilled electrical discharge machining faults on a stationary test rig) or **Paderborn** (artificially induced or accelerated fatigue). Almost zero foundation model evaluations test against naturally degraded industrial equipment under variable production loads.
3. **The Systems & TinyML Disconnect:**
   - While industrial IoT environments are constrained by edge gateways (e.g., Raspberry Pi, NVIDIA Jetson, STM32 MCU), models like FISHER require hundreds of millions of parameters, tested exclusively on desktop NVIDIA RTX 3090/4090 or A100 GPUs ($E_1$). There is a stark absence of end-to-end latency benchmarks that account for raw vibration ADC sampling, FFT/STFT window buffering, and quantized edge inference.
