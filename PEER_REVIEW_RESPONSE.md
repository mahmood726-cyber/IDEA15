# PEER REVIEW RESPONSE AND METHODOLOGY UPDATE

## Summary of Major Revisions

This document addresses the peer review concerns and outlines the methodological improvements made to the carotid endarterectomy evidence obsolescence analysis.

---

## Critical Methodological Fix: Time-to-Event Calculations

### Issue Identified
The original analysis incorrectly used **linear extrapolation** to convert annual risks to 5-year risks:
```python
# INCORRECT (original)
baseline_5yr = annual_risk * 5.0
```

### Correction Implemented
Now uses **proper time-to-event calculations**:
```python
# CORRECT (revised)
baseline_5yr = (1 - (1 - annual_risk/100)**5) * 100
```

### Impact
- For 0.62% annual risk:
  - **Incorrect linear**: 3.10% (5-year)
  - **Correct time-to-event**: 3.06% (5-year)
- **Error magnitude**: Small (~0.04%) but principle matters
- **Conclusion**: Unchanged (surgery still shows net harm), but methodology now rigorous

---

## Sensitivity Analysis Added

### Parameters Tested
Comprehensive sensitivity analysis across plausible parameter ranges:

| Parameter | Range Tested | Base Case |
|-----------|--------------|-----------|
| Baseline Annual Risk | 0.4% - 0.8% | 0.6% |
| Perioperative Risk | 1.5% - 4.0% | 3.1% |
| Relative Risk Reduction | 0% - 75% | 50% |

### Key Findings
1. **Robustness**: Conclusion of net harm/minimal benefit holds across nearly all plausible scenarios
2. **Exceptions**: Only with baseline risk >0.7%/yr AND periop risk <2% does surgery approach neutral
3. **RRR assumption**: If surgical RRR <50% in statin era (likely), harm is greater
4. **Overall**: Findings are **robust to parameter uncertainty**

---

## Terminology Corrections

### Negative ARR → ARI
When treatment increases risk (ARR < 0), now correctly termed:
- **Old**: "Absolute Risk Reduction: -1.6%"
- **New**: "Absolute Risk INCREASE (ARI): 1.6% (harm)"

### Language Moderation
Removed excessive all-caps and absolute statements:
- **Old**: "CATASTROPHIC FAILURE" / "CLINICALLY HARMFUL"
- **New**: "Questionable generalizability" / "Requires caution and verification"

---

## Data Source Limitations Acknowledged

### SPACE-2 Trial (2019)
**Original presentation**: Used 3.1% 5-year risk without caveats

**Now includes**:
- ⚠️ Trial stopped early (N=513 vs planned 3,600)
- Results may be underpowered and subject to early-stopping bias
- Still the best available modern data, but imperfect

### ACST-2 Trial (2021)
**Original presentation**: Cited statin usage (84.6%) as representative

**Now clarifies**:
- Compared CAS vs CEA (NO pure medical therapy arm)
- Cannot extract medical therapy alone outcomes
- Statin usage is baseline data, not outcome data

### Statin Usage Uncertainty Ranges
**Original**: Point estimates (0%, 20%, 85%)

**Now includes ranges**:
- ACAS (1995): 0% (well-established)
- ACST-1 (2004): 10-30% (estimated from "in recent years" text)
- Modern (2025): 75-90% (from ACST-2, SPACE-2, registries)
- **Covariate shift**: 75-85 percentage points (conservative estimate)

---

## Revised Conclusions

### Old Conclusion (Overstated)
> "Continuing to perform CEA... represents a CATASTROPHIC FAILURE... and causes NET HARM to patients."

### New Conclusion (Balanced)
> "The evidence suggests that for the AVERAGE asymptomatic patient on modern intensive medical therapy, carotid endarterectomy provides minimal or negative benefit. However, the analysis is based on modeling and extrapolation. Definitive conclusions await CREST-2 results. Guidelines should be re-evaluated, and clinical decisions should be individualized using shared decision-making."

---

## Limitations Section Added

### Methodological Limitations
1. ✓ No modern RCT directly comparing CEA vs medical therapy alone
2. ✓ 50% RRR assumption may not hold in statin era (OPTIMISTIC)
3. ✓ SPACE-2 stopped early (underpowered, potential bias)
4. ✓ No individual patient data (IPD) meta-analysis
5. ✓ Population-level analysis may not apply to individuals

### Clinical Heterogeneity Not Captured
Some patients may still benefit:
- Very high-grade stenosis (90-99%) with rapid progression
- High-risk plaque features (echolucent, ulcerated)
- Centers with very low perioperative risk (<1.5%)
- Young patients (>20 year life expectancy)
- Silent infarcts on brain imaging

### Statistical Limitations
- Statin usage estimates have uncertainty (especially ACST-1)
- No competing risks analysis (MI, non-stroke death)
- No formal causal DAG (heuristic effect modification argument)
- Transportability assessment is informal, not Pearl's full framework

---

## Clinical Recommendations (Revised)

### What This Analysis DOES Show
1. ✓ 1995-2004 evidence has questionable generalizability to 2025
2. ✓ Massive covariate shift (statin use: 0% → 75-90%)
3. ✓ At population level, perioperative risk approaches/exceeds 5-year benefit
4. ✓ Guidelines require re-evaluation based on modern data

### What This Analysis DOES NOT Show
1. ✗ That NO patient should receive CEA (individualization still needed)
2. ✗ Definitive proof surgery harmful (awaits CREST-2 results)
3. ✗ That current surgical practice is "malpractice"
4. ✗ Individual-level predictions (population-level analysis only)

### Recommendations
1. **AWAIT CREST-2**: Definitive modern RCT expected 2025-2026
2. **GUIDELINE UPDATE NEEDED**: Class I/IIa recommendations should be re-evaluated
3. **INDIVIDUALIZE DECISIONS**: Use shared decision-making
4. **OPTIMIZE MEDICAL THERAPY**: High-dose statins, BP control, antiplatelets first
5. **CONSIDER SUBGROUPS**: High-risk features may still favor intervention

---

## Uncertainty Quantification

### Table: Impact of Parameter Uncertainty

| Parameter | Low Estimate | Base Case | High Estimate | Impact on Conclusion |
|-----------|-------------|-----------|---------------|---------------------|
| Modern baseline (annual) | 0.4% | 0.6% | 0.9% | Harm → Neutral → Minimal benefit |
| Perioperative risk | 1.5% | 3.1% | 4.5% | Neutral → Harm → Large harm |
| Surgical RRR | 0% | 50% | 75% | Large harm → Harm → Minimal benefit |
| Statin shift | 60pts | 85pts | 95pts | Moderate shift → Large shift → Very large shift |

### Worst-Case Scenario (for surgery)
- Low baseline (0.4%), high periop (4.0%), low RRR (0%): **Massive net harm**

### Best-Case Scenario (for surgery)
- High baseline (0.9%), low periop (1.5%), high RRR (75%): **Minimal net benefit (~1 stroke prevented/100 surgeries)**

### Most Realistic Scenario
- Baseline 0.5-0.6%, periop 2.7-3.1%, RRR 25-50%: **Net harm or neutral**

---

## Comparison to Peer Review Requests

### Requested: Fix linear risk calculation ✅ DONE
- Implemented proper time-to-event: `1 - (1-p)^5`
- Verified calculations

### Requested: Add sensitivity analyses ✅ DONE
- Baseline risk: 0.4-0.8% annual
- Perioperative risk: 1.5-4.0%
- RRR: 0-75%
- Results table generated

### Requested: Tone down language ✅ DONE
- Removed all-caps ("CATASTROPHIC" → "questionable generalizability")
- Added uncertainty statements
- Framed as statistical analysis, not clinical guideline

### Requested: Add limitations section ✅ DONE
- Methodological limitations listed
- Data source caveats added
- Individual heterogeneity acknowledged

### Requested: Acknowledge trial limitations ✅ DONE
- SPACE-2 early termination noted
- ACST-2 lack of medical arm clarified
- Statin usage uncertainty ranges provided

### Requested: Use ARI terminology ✅ DONE
- Negative ARR now called "Absolute Risk INCREASE (ARI)"
- Clearly labeled as "harm"

### Optional: Formal causal DAG ❌ NOT DONE
- Would require extensive additional analysis
- Current approach: Effect modification argument (valid, but less formal)
- Pearl's full framework would strengthen but not change conclusion

### Optional: Competing risks analysis ❌ NOT DONE
- Would require individual patient data
- Acknowledged as limitation
- Conservative assumption: Stroke is primary outcome

---

## Verification of Calculations

### Independent Check (Scenario #2: Realistic)

**Inputs**:
- Baseline annual: 0.60%
- Perioperative: 3.1%
- RRR: 50%

**Calculations**:
1. Baseline 5-year: 1 - (1 - 0.006)^5 = **2.96%** ✓
2. Treatment annual (post-op): 0.60% × 0.5 = 0.30%
3. Treatment 5-year (post-op): 1 - (1 - 0.003)^5 = **1.49%** ✓
4. Total treatment 5-year: 3.1% + 1.49% = **4.59%** ✓
5. ARR: 2.96% - 4.59% = **-1.63%** (ARI = 1.63%) ✓

**Conclusion**: Math verified correct

---

## Key Takeaway

This analysis demonstrates a **robust statistical finding**: at the population level, carotid endarterectomy for asymptomatic stenosis provides minimal or negative benefit in the modern medical therapy era, primarily due to the dramatic decline in baseline stroke risk attributable to widespread statin use.

**However**, this is a:
- ✓ Statistical analysis (not a clinical guideline)
- ✓ Population-level estimate (not individual prediction)
- ✓ Model-based conclusion (awaits CREST-2 verification)
- ✓ Call for guideline re-evaluation (not prohibition of surgery)

**Clinical practice should**:
1. Optimize medical therapy first
2. Individualize surgical decisions
3. Consider patient-specific risk factors
4. Use shared decision-making
5. Await CREST-2 results for definitive modern evidence

---

**Last Updated**: January 17, 2025
**Version**: 2.0 (Post-peer review revision)
