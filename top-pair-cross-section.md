# Top-quark pair cross sections and higher-order corrections

## cms-ttbar-xsec-13p6-prediction
- claim: At 13.6 TeV the SM NNLO+NNLL (Top++ v2.0) prediction of the tt̄ cross section, for m_t = 172.5 GeV and PDF4LHC21, is 924 +32 −40 pb; CMS normalises its tt̄ signal samples to it.
- sources:
  - CMS:2023qyl, Sec. 1, p. 2 (PDF p. 3): "assuming a top quark mass of mt = 172.5 GeV, and using the PDF4LHC21 parton distribution"
  - CMS:2023qyl, macro used in Sec. 1 and 3 (LaTeX source): "\newcommand{\xsecpred}{\ensuremath{924\hspace{1pt}^{+32}_{-40}\pb}\xspace}"
  - CMS:2023qyl, Sec. 3, p. 4 (PDF p. 5): "The tt signal samples are normalized to the NNLO+NNLL cross"
- verified: 2026-12-16, PDF text and LaTeX source (TOP-22-012_temp.tex) of arXiv:2303.10680
- status: verified
- used-in: boostedV:planning/shower_production/powheg_pilot.md

## ttbar-ew-corrections-high-pt-negative
- claim: Electroweak corrections to tt̄ production are negative at high momentum transfer (Sudakov region): relative to NNLO QCD at 13 TeV the EW correction to the average top pT spectrum ranges from +2% at low pT to −25% at pT ~ 3 TeV, comparable to the scale band already at pT ~ 500 GeV; for partonic energies far above m_t the weak corrections may reach nearly twenty percent.
- sources:
  - Czakon:2017wor, Sec. 2, p. 5 (PDF p. 6): "to NNLO QCD, the correction ranges from +2% at low pT,avt to -25% at pT,avt ∼ 3 TeV."
  - Czakon:2017wor, Sec. 2, p. 5 (PDF p. 6): "The correction is significant and is comparable to the scale variation band already for"
  - Kuhn:2013zoa, Sec. 1, p. 2: "large negative corrections. These may reach nearly twenty percent"
- verified: 2026-12-16, PDF texts of arXiv:1705.04105v2 (Sec. 2) and arXiv:1305.5773v2 (Sec. 1); the size at pT 0.5-1 TeV is not stated in the text (only in Fig. 1 of 1705.04105)
- status: verified
- used-in: boostedV:planning/shower_production/answers_hardprocess.md
