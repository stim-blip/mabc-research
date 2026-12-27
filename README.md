# Hard to Fool Across Asset Classes: Orthogonality, Dynamic Money Management, and Real-Lot Execution Across 1.09 Billion Ticks

**Author:** Muhammad Nizar, Independent Quantitative Researcher  
**Version:** 1.0 (December 28, 2026) · **Series:** Monograph No. 3 (*Hard to Fool* Trilogy) · **JEL:** G11, G14, G17, C52, C58  
**Links:** [Portfolio](https://stim-blip.github.io/) · [LinkedIn](https://www.linkedin.com/in/muhammad-nizar-dev/) · [GitHub](https://github.com/stim-blip)

> **[Full 12-Page Monograph (PDF) + `five_gate_audit.py` Validation Toolkit on Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-multi-asset)** · **[Read Free 2-Page Sample Excerpt (PDF)](MABC_Free_Sample_2Pages.pdf)**

---

## Research Scope and Pipeline

Public summary and exhibits from Monograph No. 3 integrating systematic Gold (309.4M ticks) and systematic Crypto (785.6M ticks) across **1.095 billion real bid-ask ticks** (`2020–2026`), evaluating 9 causal dynamic money-management overlays and discrete contract quantization from `$2,500` to `$100,000`.

| Dimension | Specification |
|---|---|
| Combined Tick Archive | `1.095B` raw bid-ask ticks (`309.4M` Gold + `785.6M` Crypto, `2020–2026`) |
| Cross-Asset Alignment | Daily return correlation `Corr(Gold, Crypto) = +0.085` (near-orthogonal diversification) |
| Money-Management Arena | 9 causal overlays (`MM0–MM8`) audited raw, equal-vol `10%`, and `2x` total cost stress |
| Real-Lot Execution Audit | Exact discrete contract quantization and margin safety across `$2.5k–$100k` retail equity tiers |
| Trilogy-Wide Governance | `N = 112` cumulative trials (`52` Gold + `51` Crypto + `9` MM), Five-Gate Audit, and `15,000+` Monte Carlo paths |

---

## Abstract

Adding a textbook volatility-targeting, risk-parity, or Kelly overlay onto already volatility-targeted strategies frequently degrades performance through a **double volatility-scaling trap**: it scales capital down on high-conviction days (`+1.29` Sharpe) and scales up on weak-signal days (`+2.03` Sharpe). Across **1.095 billion real bid-ask ticks** combining systematic Gold (`MHGS`) and systematic Crypto (`MPCS`), this monograph documents three empirical results. First, near-zero daily return correlation (`+0.085`) lifts portfolio Sharpe from `+1.25` (Gold) and `+1.45` (Crypto) to `+1.68` under a static 50/50 blend (`MM0`). Second, causal Conviction Breadth sizing (`MM3`) avoids the volatility-scaling trap, cleanly separating high-confluence days (`+2.33` Sharpe) from low-confluence days (`+0.94`, `+1.40` spread) across `9/9` parameter neighbors, raising performance to **+1.72 Sharpe** (`+13.69%` CAGR, `7.64%` vol, `−7.2%` MaxDD vs. `−49.2%` passive, `1.89` Calmar, `99.8%` 3-year bootstrap win rate). Third, discrete real-lot quantization reveals that full three-symbol retail execution stabilizes at **`$25,000+`**.

| Portfolio (7Y Real Ticks, 2020–2026) | CAGR | Ann. Vol | Sharpe | MaxDD | Calmar | Q+ | Holdout SR |
|---|---:|---:|---:|---:|---:|---:|---:|
| **MABC Blend + Conviction Sizing (MM3)** | **+13.69%** | **7.64%** | **+1.72** | **−7.2%** | **1.89** | **22/28** | **+0.96** |
| Static 50/50 Multi-Asset Blend (MM0) | +13.10% | 7.60% | +1.68 | −7.5% | 1.74 | 23/28 | +0.93 |
| 2x Total Cost Stress (MM3) | +12.83% | 7.64% | +1.62 | −7.5% | 1.72 | 21/28 | +0.88 |
| Passive 50/50 Gold + Crypto B&H | +35.15% | 35.97% | +1.02 | −49.2% | 0.71 | 18/28 | −0.19 |

---

## Selected Exhibits

### Figure 1. Cross-Asset Orthogonality and 9-Overlay Money-Management Arena
![Gold-Crypto Correlation and MM Arena](figures/fig1_orthogonality_mm_excerpt.png)

### Figure 2. The Double Volatility-Scaling Trap and 9/9 Parameter Plateau
![Opportunity-Conditioning and Plateau](figures/fig2_vol_trap_plateau_excerpt.png)

### Figure 3. 7-Year Multi-Asset Equity and Drawdown vs. Passive 50/50 Benchmark
![7-Year Multi-Asset Equity and Drawdown](figures/fig3_blend_equity_excerpt.png)

---

## Contents of the Full Monograph (12 Pages)
1. Introduction and Cross-Asset Diversification Thesis
2. Related Literature (19 verified academic and practitioner references)
3. 1.095B-Tick Alignment, Formal Sizing Equations (1)–(3), and Bit-for-Bit Causality Checks
4. Nine-Overlay Arena (`MM0–MM8`), Proof of the Double Volatility-Scaling Trap, and `3x3` MM3 Plateau
5. Discrete Real-Lot Contract Quantization (`$2,500` to `$100,000`) and Margin Safety Audit
6. Trilogy-Wide Five-Gate Overfitting Audit (`N = 112`) and `15,000+` Monte Carlo Validation
7. Forward Demo Reconciliation Protocol, Limitations, and Conclusion
- Appendix A: Standalone `five_gate_audit.py` Validation Toolkit Guide

> **[Get the Full 12-Page Monograph PDF + `five_gate_audit.py` on Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-multi-asset)**

---

## The *Hard to Fool* Quantitative Research Trilogy
1. **Monograph No. 1 (Gold):** [stim-blip/mhgs-research](https://github.com/stim-blip/mhgs-research) · [Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-gold)
2. **Monograph No. 2 (Crypto):** [stim-blip/mpcs-research](https://github.com/stim-blip/mpcs-research) · [Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-crypto)
3. **Monograph No. 3 (Multi-Asset + Dynamic MM):** [stim-blip/mabc-research](https://github.com/stim-blip/mabc-research) *(this repository)* · [Gumroad](https://pribonezz.gumroad.com/l/hard-to-fool-multi-asset)

---

## Citation (BibTeX)
```bibtex
@techreport{nizar2026hardtofoolmultiasset,
  author      = {Muhammad Nizar},
  title       = {Hard to Fool Across Asset Classes: Orthogonality, Dynamic Money Management, and Real-Lot Execution Across 1.09 Billion Ticks},
  year        = {2026},
  month       = {December},
  institution = {Independent Quantitative Research},
  note        = {Version 1.0, Multi-Asset Blend + Conviction Sizing (MABC) Monograph, Series No. 3}
}
```

---
*Disclaimer: This repository holds research summaries, watermarked exhibits, and a 2-page sample excerpt for educational and quantitative research purposes only. Proprietary trading parameters, venue identifiers, and live execution code are withheld. Nothing here is investment advice.*
