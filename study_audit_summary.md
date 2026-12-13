# Study Audit Summary (n = 19)

This summary aggregates the sanitized coding of 19 core industrial sensor foundation model (SFM), transfer precursor, benchmark, and survey studies against the **Beyond Test-Rig Accuracy** evaluation protocol.

## 1. Corpus Breakdown by Study Type
- **Core Foundation Models:** 8 studies (42.1%)
- **Transfer Precursors / Methods:** 6 studies (31.6%)
- **Landscape Surveys:** 3 studies (15.8%)
- **Benchmark / Audit Studies:** 2 studies (10.5%)

## 2. Generalization Evidence Ladder ($G_0 \rightarrow G_6$)
| Tier | Description | Count | Share |
| :--- | :--- | :---: | :---: |
| **$G_1$** | Run / Temporal split | 3 | 15.8% |
| **$G_2$** | Cross-Regime / Condition (same physical rig) | 11 | 57.9% |
| **$G_3$** | Unseen Physical Unit | 1 | 5.3% |
| **$G_4$** | External Dataset / Site | 4 | 21.1% |
| **$G_5$** | Cross-Asset Family (e.g., bearing $\rightarrow$ gearbox) | 0 | 0.0% |
| **$G_6$** | Prospective Live Stream | 0 | 0.0% |

## 3. Edge & Systems Realism ($E_0 \rightarrow E_5$)
| Tier | Description | Count | Share |
| :--- | :--- | :---: | :---: |
| **$E_0$** | No system data / Parameter count only | 4 | 21.1% |
| **$E_1$** | Desktop / Server GPU profiler (RTX / A100) | 8 | 42.1% |
| **$E_2 / E_3$** | Edge / Embedded hardware (Jetson / MCU) | 7 | 36.8% |
| **$E_4 / E_5$** | On-site shadow pilot / Lifecycle tracking | 0 | 0.0% |

## 4. Operational Reliability ($R_0 \rightarrow R_4$)
| Tier | Description | Count | Share |
| :--- | :--- | :---: | :---: |
| **$R_0$** | Accuracy / F1 only | 3 | 15.8% |
| **$R_1$** | Noise / False alarm discussion | 9 | 47.4% |
| **$R_2$** | Calibration / Open-set / Unknown fault | 7 | 36.8% |
| **$R_3 / R_4$** | Selective prediction / Safe adaptation rollback | 0 | 0.0% |
