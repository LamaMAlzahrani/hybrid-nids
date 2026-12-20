# Hybrid Network Intrusion Detection System (NIDS)

**Signature-Based + Machine Learning Anomaly Detection**

A real-time network intrusion detection system that pairs **Snort** signature matching with a **Random Forest** anomaly classifier trained on the **CICIDS2017** dataset. Together they detect both known attacks and zero-day attacks.

> Course project: *Engineering Design Process & Tools* (2025/2026)
> Author: **Lama Al-Zahrani**
> Full design report: [`Hybrid-NIDS-Report.pdf`](Hybrid-NIDS-Report.pdf)

---

## Why Hybrid?

| Approach | Known attacks | Zero-day attacks | False positives |
|---|---|---|---|
| Signature only (e.g. Snort) | ✅ | ❌ | Medium |
| ML only | ⚠️ | ✅ | High |
| **Hybrid (this project)** | ✅ | ✅ | **Low** |

---

## Results (CICIDS2017, 30% stratified hold-out, 561,000 flows)

| Metric | Target | Measured |
|---|---|---|
| Detection Rate (Recall) | ≥ 95% | **98.9%** |
| Accuracy | – | **97.2%** |
| False Positive Rate | ≤ 5% | **4.5%** |
| Avg. classification latency | ≤ 500 ms | **87 ms** |
| Throughput | ≥ 100 Mbps, ≤ 1% loss | **110 Mbps, 0.3% loss** |
| Auto-restart after crash | ≤ 60 s | **8 s** |

**Confusion matrix**

| | Predicted BENIGN | Predicted ATTACK |
|---|---|---|
| **Actual BENIGN** | 261,842 (TN) | 12,441 (FP) |
| **Actual ATTACK** | 3,201 (FN) | 283,516 (TP) |

---

## Architecture

```
                 ┌──────────────────────┐
 Network ───────▶│ M1  Packet Capture    │  Scapy / libpcap
 Interface       └─────────┬────────────┘
                 ┌─────────┴──────────┐
                 ▼                    ▼
   ┌──────────────────────┐  ┌──────────────────────┐
   │ M2 Feature Extraction │  │ M3 Signature Engine   │  Snort 2.9 rules
   │ 43 flow features      │  └──────────┬───────────┘
   └──────────┬───────────┘             │
              ▼                          │
   ┌──────────────────────┐             │
   │ M4 ML Detection       │  Random     │
   │ (confidence ≥ 0.85)   │  Forest     │
   └──────────┬───────────┘             │
              └────────────┬─────────────┘
                           ▼
              ┌──────────────────────────┐
              │ M5 Alert Dashboard        │  Django + SQLite
              │ filter · export CSV       │
              └──────────────────────────┘
```

| Module | Role |
|---|---|
| **M1 Packet Capture** | Promiscuous-mode capture, bounded queue with backpressure |
| **M2 Feature Extraction** | Groups packets into flows by 5-tuple; extracts 43 CICIDS2017-schema features |
| **M3 Signature Engine** | Snort in NIDS mode; Python watchdog parses alerts (TCP/UDP and ICMP) |
| **M4 ML Engine** | Random Forest + fitted scaler; raises an alert when the label ≠ BENIGN and confidence ≥ 0.85 |
| **M5 Dashboard** | Django web UI: filtering, pagination, CSV export, 90-day retention |

---

## Tech Stack

`Python 3.10` · `Scapy` · `Snort 2.9.20` · `Scikit-learn 1.3` · `Pandas` · `NumPy` · `Django 4.2` · `SQLite` · `Ubuntu 22.04` · `systemd`

---

## Key Debugging Highlights

| Bug | Module | Root cause | Fix | Impact |
|---|---|---|---|---|
| BUG-01 | M2 | Race condition on the flow dictionary | `threading.Lock` | 0 dropped flows |
| BUG-02 | M4 | **Data leakage**: scaler fitted on the full dataset | Fit the scaler on the training split only | FPR **11% → 4.5%** |
| BUG-03 | M3 | Regex missed ICMP alerts (no ports) | Two regex patterns | 100% of alerts parsed |
| BUG-04 | M1 | Unbounded queue overflowed | Bounded queue + backpressure | Loss **3.2% → 0.3%** |
| BUG-05 | M5 | No pagination at 50K+ alerts | Django Paginator + DB index | Pages load in under 400 ms |

---

## Model Training

- Dataset: **CICIDS2017** (Canadian Institute for Cybersecurity, UNB)
- Preprocessing: remove NaN/Inf rows, drop duplicates, `StandardScaler` (fitted on the training split only)
- Split: 70 / 30, stratified
- Model: `RandomForestClassifier(n_estimators=100, class_weight='balanced')`
- The model and scaler are serialized together to `model.pkl`

---

## Standards Referenced

IEEE 802.3 · NIST SP 800-94 · ISO/IEC 27001:2022 · RFC 5424

---

## References

1. I. Sharafaldin, A. H. Lashkari, A. A. Ghorbani, *Toward Generating a New Intrusion Detection Dataset*, ICISSP 2018.
2. L. Breiman, *Random Forests*, Machine Learning 45(1), 2001.
3. M. Roesch, *Snort: Lightweight Intrusion Detection for Networks*, USENIX LISA 1999.
4. NIST SP 800-94, *Guide to Intrusion Detection and Prevention Systems*.
