# top-pair-smeft

## ttbar-lo-dim6-partonic-xsec
- claim: At order 1/Lambda^2 (interference with the SM only) the LO partonic cross sections of top pair production with the chromomagnetic operator O_hg = (H Qbar) sigma^{mu nu} T^A t G^A_{mu nu} and colour-octet four-quark operators are: d sigma/dt (gg -> tt) = d sigma_SM/dt + sqrt(2) alpha_s g_s (v m_t / s^2) (c_hg / Lambda^2) (1/(6 tau1 tau2) - 3/8); d sigma/dt (qq -> tt) = d sigma_SM/dt (1 + (c_Vv +- c_Vv-prime/2) s / (g_s^2 Lambda^2)) + (alpha_s / (9 s^2 Lambda^2)) ((c_Aa +- c_Aa-prime/2) s (tau2 - tau1) + 4 sqrt(2) g_s c_hg v m_t), upper (lower) sign for up (down) quarks, with tau1 = (m_t^2 - t)/s, tau2 = (m_t^2 - u)/s, rho = 4 m_t^2/s, v = 246 GeV, and SM cross sections (4 pi alpha_s^2 / (9 s^2)) (tau1^2 + tau2^2 + rho/2) and (pi alpha_s^2 / s^2) (1/(6 tau1 tau2) - 3/8) (rho + tau1^2 + tau2^2 - rho^2/(4 tau1 tau2)).
- sources:
  - Degrande:2010kt, Sec. 3.1 (Partonic differential cross sections), the four equations after "Their expressions are" (source labels qq, gg, SMqq, SMgg): "where the upper (lower) sign is for the up (down) quarks and"
- verified: 2026-12-10, arXiv PDF text and LaTeX source (src/DGGMS_final.tex lines 584-600) read; quote found
- status: verified

## ttbar-dim6-fourquark-combinations
- claim: In q qbar -> t tbar at order 1/Lambda^2, the colour-octet four-quark operators (LL: O_Qq^(8,1), O_Qq^(8,3); RR: O_tu^(8), O_td^(8); LR: O_Qu^(8), O_Qd^(8), O_tq^(8)) enter the spin-summed cross section only through c_Vv = c_Rv + c_Lv with c_Rv = c_tq/2 + (c_tu + c_td)/4, c_Lv = c_Qq^(8,1)/2 + (c_Qu + c_Qd)/4, its isospin-1 partner c_Vv-prime = (c_tu - c_td)/2 + (c_Qu - c_Qd)/2 + c_Qq^(8,3), and, odd in the scattering angle (forward-backward asymmetry), c_Aa = c_Ra - c_La with c_Ra = -c_tq/2 + (c_tu + c_td)/4, c_La = -c_Qq^(8,1)/2 + (c_Qu + c_Qd)/4 and c_Aa-prime = (c_tu - c_td)/2 - (c_Qu - c_Qd)/2 + c_Qq^(8,3).
- sources:
  - Degrande:2010kt, Sec. 2.2, the unnumbered equations defining c_Vv and c_Aa and Eq. (15) (label isospin1) with the equation after it: "and the forward-backward asymmetry will depend on the combination"
- verified: 2026-12-10, arXiv PDF text and LaTeX source (src/DGGMS_final.tex lines 290-338) read; quote found
- status: verified

## ttbar-lo-dim6-even-odd-angle
- claim: In the O(1/Lambda^2) LO partonic cross sections dsigma/dt of Degrande et al. (Eq. (27) for q qbar, Eq. (28) for gg, functions of s and tau_{1,2} = (m_t^2 - t or u)/s, with m_t^2 - t = (s/2)(1 - beta cos theta), Eq. (32)), every term is even under theta -> pi - theta except the one proportional to c_Aa ± c_Aa-prime/2, which multiplies s (tau_2 - tau_1) = s beta cos theta; gg depends only on c_hg.
- sources:
  - Degrande:2010kt, Sec. 3.1, Eqs. (27)-(28), p. 11: "the two parton-level cross sections for tt̄ production at"
  - Degrande:2010kt, Sec. 3.1, after Eq. (32), p. 11: "All the contributions to the tt̄ differential cross section but the one proportional to"
  - Degrande:2010kt, Sec. 3.1, after Eq. (32), p. 11: "are invariant under θ → π − θ."
  - Degrande:2010kt, Sec. 2.2, p. 6: "these axial operators can only contribute to observables that are odd functions of the scattering angle"
- verified: 2026-12-16, arXiv PDF text and LaTeX source read at the location; quote found (src/DGGMS_final.tex lines 576-615)
- status: verified
- used-in: boostedV:notes/Vpol_tt_semi_AN

## smeftsim-topu3l-mwscheme
- claim: SMEFTsim 3.0: topU3l is a flavour option (U(2)^3 symmetry for the quarks, the light two generations, with the third generation as independent fields; U(3)^2 for the leptons); MwScheme is the {m_W, m_Z, G_F} electroweak input scheme (alphaScheme the {alpha_em, m_Z, G_F} one), recommended for processes with W bosons.
- sources:
  - Brivio:2020onw, Sec. 7, p. 51: "Allowed options for Flavor are general, U35, MFV, top, topU3l. Allowed options for Scheme are alphaScheme, MwScheme."
  - Brivio:2020onw, Sec. 3.4, p. 22: "top, topU3l: U (2)3 symmetry in the quark sector"
  - Brivio:2020onw, Sec. 3.4, p. 23: "It is implemented in the topU3l models."
  - Brivio:2020onw, Sec. 8.4, p. 64: "level using SMEFTsim in the U35 flavor-symmetric, {mW , mZ , GF } input scheme version."
  - Brivio:2020onw, Sec. 8.4, p. 64: "import model SMEFTsim_U35_MwScheme_UFO - vbf"
  - Brivio:2020onw, Sec. 8, p. 57: "the use of the {mW , mZ , GF } input scheme is particularly recommended for processes involving W bosons, as it avoids the problematic introduction of SMEFT"
- verified: 2026-12-16, arXiv PDF text and LaTeX source read at the location; quote found
- status: verified
- used-in: boostedV:notes/Vpol_tt_semi_AN

## ttbar-ctg-nlo-qcd
- claim: NLO QCD predictions for tt̄ production induced by the top chromomagnetic dipole moment (O_tG) exist, matched to parton showers; NLO corrections increase the dipole contribution by about 50% at the LHC.
- sources:
  - BuarqueFranzosi:2015jrv, Abstract, p. 1: "We present predictions at NLO accuracy in QCD for top-quark pair production induced by an"
  - BuarqueFranzosi:2015jrv, Abstract, p. 1: "We find that NLO corrections increase the contribution from the dipole moment by about 50% at"
- verified: 2026-12-16, PDF text of arXiv:1503.08841v1 (abstract)
- status: verified
- used-in: boostedV:planning/shower_production/answers_hardprocess.md

## mg5-nlo-reweighting-needs-born-real-virtual
- claim: NLO-accurate reweighting in MadGraph5_aMC@NLO factorises the Born, real and finite virtual matrix elements, so each hypothesis needs its own; the authors recommend trying the naive LO-like reweighting first and moving to the slower NLO method if accuracy is lost.
- sources:
  - Mattelaer:2016gcx, Sec. 3.2, p. 4: "In order to have an accurate NLO re-weighting method, one should explicitly factorise out the dependence in the (various) matrix elements"
  - Mattelaer:2016gcx, Sec. 3.2, p. 4: "the real squared matrix element –R– and in the finite piece of the virtual –V–"
  - Mattelaer:2016gcx, Sec. 5, p. 8: "move forward to the slower NLO method."
- verified: 2026-12-16, PDF text of arXiv:1607.00763v1 (Sec. 3.2, conclusions)
- status: verified
- used-in: boostedV:planning/shower_production/answers_hardprocess.md
