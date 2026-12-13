<p align="center">
  <img src="hero_banner.svg" alt="Can Foundation Models Leave the Test Rig? Hero Banner" width="100%"/>
</p>

# Can Foundation Models Leave the Test Rig?

**Cross-Asset Generalization and Deployment Readiness in Industrial Sensor Foundation Models**

This repository presents a systematic, claim-versus-evidence audit of **19 core industrial sensor foundation model (SFM)**, transfer precursor, benchmark, and survey studies. Moving beyond descriptive architectural cataloging, we evaluate whether published models substantiate their claims of zero-shot cross-asset generalization, edge feasibility, and operational reliability.

---

## Architecture & Evidence Walkthrough

<p align="center">
  <a href="explainer_demo.mp4"><img src="explainer_preview.gif" width="85%" alt="4:3 Ligne-Claire Explainer Preview"/></a>
</p>

<p align="center">
  <img src="architecture_diagram.svg" alt="Evidence Audit & DEP Architecture" width="100%"/>
</p>

---

## Key Empirical Findings ($n = 19$ Studies)

<p align="center">
  <img src="corpus_stats.svg" alt="Empirical Corpus Distribution" width="100%"/>
</p>

- **The Generalization Illusion ($G_2$ Confinement):** **57.9%** ($11/19$) of audited studies operate strictly at **$G_2$** (cross-condition transfer on the *same physical test rig*). Genuine cross-asset family transfer (**$G_5$**) and prospective live-stream validation (**$G_6$**) remain at **0.0%**.
- **Test-Rig Dominance ($L_{11}$):** Over 70% of evaluations rely on artificial bearing test benches—most notably **CWRU** and **Paderborn (PU)**—often masking full-data normalization leakage ($L_5$) and test-tuned thresholds ($L_8$).
- **Edge Hardware Vacuum ($E_0/E_1$ vs. $E_4/E_5$):** **42.1%** ($8/19$) report only desktop/server GPU latencies ($E_1$), **21.1%** ($4/19$) report no systems data ($E_0$), and **0.0%** report on-site shadow pilots ($E_4$) or lifecycle tracking ($E_5$).
- **Reliability & Abstention Gap ($R_3/R_4$):** While **36.8%** ($7/19$) discuss calibration or open-set faults ($R_2$), **0.0%** implement selective prediction/abstention ($R_3$) or safe adaptation rollback ($R_4$).

---

## Repository Contents

| File | Description |
| :--- | :--- |
| [`corpus_summary.json`](corpus_summary.json) | Sanitized metadata and corpus-level coding for the 19 audited studies |
| [`study_audit_summary.md`](study_audit_summary.md) | Aggregated G/E/R distributions and corpus breakdown |
| [`audit_synthesis_table.md`](audit_synthesis_table.md) | Master comparative audit matrix across all 19 study families |
| [`paper_outline.tex`](paper_outline.tex) | Sanitized IEEEtran LaTeX manuscript structure |
| [`ref_sample.bib`](ref_sample.bib) | Sample BibTeX entries for core industrial SFM studies |
| [`hero_banner.svg`](hero_banner.svg) | Pure SVG hero banner |
| [`architecture_diagram.svg`](architecture_diagram.svg) | Pure SVG diagram of the Threat Model, 3-Axis Audit, and DEP (GAREVO) |
| [`corpus_stats.svg`](corpus_stats.svg) | Pure SVG distribution charts for $G$, $E$, and $R$ tiers |
| [`explainer_demo.mp4`](explainer_demo.mp4) | 4:3 (`1280×960` @ 30fps) Ligne-Claire Ink Story explainer video |
| [`explainer_preview.gif`](explainer_preview.gif) | Animated preview (`640×480`) of the explainer video |
