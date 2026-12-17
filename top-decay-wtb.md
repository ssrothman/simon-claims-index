# top-decay-wtb

## wtb-anomalous-helicity-widths
- claim: For a general Wtb vertex with couplings V_L, V_R (vector) and g_L, g_R (tensor, sigma^{mu nu} q_nu / M_W), the partial widths of t -> W b into W helicity 0 and +-1 are Gamma_0 = g^2 |q| A_0 / (32 pi), Gamma_+- = g^2 |q| (B_0 +- 2 |q|/m_t B_1) / (32 pi), with form factors A_0, B_0, B_1 given to first order in m_b/m_t; for V_L = 1, real g_R and m_b = 0 they reduce to Gamma_0 proportional to (m_t/M_W - g_R)^2, Gamma_- proportional to 2 (1 - g_R m_t/M_W)^2 and Gamma_+ = 0 (the reduction is ours, from the paper Eq. (5)).
- sources:
  - Aguilar-Saavedra:2010ljg, Sec. 2, Eqs. (1), (4), (5) and the unnumbered equation that follows them, p. 5: "can be straightforwardly obtained from Eqs. (4), (5)"
- verified: 2026-12-10, arXiv PDF text and LaTeX source (src/WT.tex lines 151-156, 196-253, 280) read; quote found; the m_b = 0 reduction derived by hand from Eq. (5)
- status: verified

## wtb-normal-polarisation-cp
- claim: In t -> W b, a net W polarisation along the normal direction N = s_t x q (Gamma^N_+ != Gamma^N_-) arises only from complex phases of the Wtb couplings: Gamma^N_+- = g^2 |q| ((A_0 + B_0)/2 +- (pi/4) (|q|/M_W) D_1) / (32 pi), with D_1 = -4 x_b Im[V_L V_R^* + g_L g_R^*] - 2 (m_t/M_W) Im[V_L g_R^* - V_R g_L^*] (1 - x_W^2); it is T-odd, not a genuine CP-violating observable if absorptive parts are present.
- sources:
  - Aguilar-Saavedra:2010ljg, Sec. 2, Eq. (5) (D_1) and the equation for Gamma^N before Eq. (9), with footnote 2, p. 6: "can only be produced if CP is violated in the t → W b decay"
- verified: 2026-12-10, arXiv PDF text and LaTeX source (src/WT.tex lines 250-251, 326-332) read; quote found
- status: verified

## w-helicity-fractions-nnlo-sm
- claim: Standard Model W helicity fractions in unpolarized t -> b W, with O(alpha_s^2) QCD, the lower orders, the leading electroweak corrections and (for F+) the b-mass effect: F_L (longitudinal, = rho_00) = 0.687(5), F+ = 0.0017(1), F- = 0.311(5), for m_W = 80.401 GeV and m_t = 172.8 GeV; the errors combine m_t, m_b, m_W, alpha_s and an estimate of higher orders, and are dominated by m_t for F_L and F-.
- sources:
  - Czarnecki:2010gb, abstract and Eq. (2), p. 1: "FL = 0.687(5), F+ = 0.0017(1), and F− = 0.311(5)."
  - Czarnecki:2010gb, p. 1, text after Eq. (1): "80.401(43) GeV [13] and mt = 172.8(1.3) GeV [14] we"
  - Czarnecki:2010gb, p. 1, text before Eq. (2): "In addition to the O α2s effects computed in this paper, we include the lower-order contribution (Born + O (αs )) [19–21], the leading electroweak"
  - Czarnecki:2010gb, p. 1, text after Eq. (2): "result from the experimental"
  - Czarnecki:2010gb, p. 1, text after Eq. (2): "error on the top mass."
- verified: 2026-12-11, arXiv PDF text (literature/.cache) read at the location; quote found
- status: verified

## w-helicity-fractions-qcd-orders
- claim: For m_b = 0, m_W = 80.401 GeV, m_t = 172.8 GeV and alpha_s(m_t) = 0.1073, the QCD orders of the W helicity fractions in t -> b W are F_L = 0.6978 (LO) - 0.0075 (NLO increment) - 0.0023 (NNLO increment), F+ = 0 + 0.00103 + 0.00023, F- = 0.3022 + 0.0065 + 0.0021 (fractions as ratios of the rates summed to each order); NNLO adds about a third to the NLO shift.
- sources:
  - Czarnecki:2010gb, Eq. (15), p. 4: "FL = 0.6978 − 0.0075 − 0.0023"
  - Czarnecki:2010gb, Eq. (15), p. 4: "F+ = 0 + 0.00103 + 0.00023 ,"
  - Czarnecki:2010gb, Eq. (15), p. 4: "F− = 0.3022 + 0.0065 + 0.0021"
  - Czarnecki:2010gb, p. 4, before Eq. (15): "For our numerical results we use αs (mt ) = 0.1073(24)"
  - Czarnecki:2010gb, p. 4, after Eq. (15): "NNLO corrections increase these by approximately a"
  - Czarnecki:2010gb, p. 2: "Since we set the mass of the bottom quark to zero"
- verified: 2026-12-11, arXiv PDF text (literature/.cache) read at the location; quote found
- status: verified

## w-helicity-definition-beyond-lo
- claim: Beyond LO the W helicity rates of t -> X_b W are defined inclusively over the gluon radiation (the NNLO rates come from the imaginary part of the top self-energy, all cuts; at NLO the one-loop and the full tree-graph t -> b W g rate are added, no cut on the gluon), with the W helicity projected along the W momentum in the top rest frame, and measured by the polar angle of the charged (anti)lepton in the W rest frame relative to the W direction (cascade frame).
- sources:
  - Czarnecki:2010gb, p. 2-3: "decay width from the imaginary part of top-quark selfenergy diagrams,"
  - Czarnecki:2010gb, p. 3, after Eq. (5): "is the momentum of the W boson which propagates in the"
  - Czarnecki:2010gb, p. 3, footnote 3: "p = (mt ; 0, 0, 0) in the rest frame of the top quark such that"
  - Fischer:2000kx, Sec. II, p. 1: "the polar angle θ is measured in the W rest"
  - Fischer:2000kx, Sec. II, p. 1: "The angle θ denotes the polar angle between the W + momentum direction and the antilepton"
  - Fischer:2000kx, Sec. IV, p. 3: "We add together the Born term, the one-loop and"
  - Fischer:2000kx, Sec. IV, p. 3: "the tree-graph contribution."
- verified: 2026-12-11, arXiv PDF text (literature/.cache) read at the location; quote found
- status: verified

## w-helicity-nlo-qcd-shift
- claim: The O(alpha_s) QCD corrections lower the normalized longitudinal rate Gamma_L/Gamma of unpolarized t -> b W by 1.06% (relative) and raise Gamma_-/Gamma by 2.17%, and give Gamma_+/Gamma = 0.10%, for m_t = 175 GeV, m_W = 80.419 GeV, alpha_s(m_t) = 0.107, m_b = 0; the whole O(alpha_s) transverse-plus rate comes from real gluon emission (the one-loop vertex does not contribute to it).
- sources:
  - Fischer:2000kx, abstract and Sec. V, p. 4: "The radiative corrections lower the normalized longitudinal rate ΓL /Γ by 1.06% and increase the normalized transverseminus rate Γ− /Γ by 2.17%."
  - Fischer:2000kx, Sec. V, p. 4: "For the normalized transverse-plus rate Γ+ /Γ we obtain a mere 0.10%"
  - Fischer:2000kx, Sec. V, p. 4: "Our input values are mt = 175 GeV and mW ="
  - Fischer:2000kx, Sec. V, p. 4: "we use αs (mt ) = 0.107 which was evolved downward"
  - Fischer:2000kx, Sec. IV, p. 4: "Note that the entire O(αs ) contribution to the transverse-plus rate comes from the tree-graph contribution since the one-loop graph does not contribute to the transverse-plus rate"
- verified: 2026-12-11, arXiv PDF text (literature/.cache) read at the location; quote found
- status: verified

## w-helicity-ew-fw-corrections
- claim: One-loop electroweak (G_F scheme) and W finite-width corrections to the W helicity rates of t -> b W (m_t = 175 GeV, m_W = 80.419 GeV, Gamma_W = 2.12 GeV) relative to the Born rates: Gamma_L: +1.32% (EW), -1.38% (FW); Gamma_-: +2.06% (EW), -1.97% (FW); total width +1.54% (EW), -1.55% (FW); the electroweak and finite-width corrections nearly cancel; finite top width and production-decay cross-talk are not included.
- sources:
  - Do:2002ky, Eq. (16), p. 3: "0.703(1 − 0.0951(QCD) + 0.0132(EW)"
  - Do:2002ky, Eq. (15), p. 3: "Γ̂− = 0.297(1 − 0.0656(QCD) + 0.0206(EW)"
  - Do:2002ky, Eq. (15), p. 3: "− 0.0197(FW) − 0.00172(mb 6= 0))"
  - Do:2002ky, Eq. (16), p. 3: "− 0.0138(FW) − 0.00357(mb 6= 0))"
  - Do:2002ky, Sec. I, p. 1: "+1.54% (electroweak one-loop)"
  - Do:2002ky, Sec. I, p. 1: "0.27% [13,14,15] (for mb = 4.8 GeV [16]) and 1.55% [17],"
  - Do:2002ky, p. 3: "It is quite remarkable that the electroweak corrections tend to cancel the finite width corrections in both cases."
  - Do:2002ky, p. 3: "We have not taken into account possible effects coming from the finite width of the top quark."
  - Do:2002ky, p. 3: "Also there can be QED and QCD cross-talk between the production and decay processes"
- verified: 2026-12-11, arXiv PDF text (literature/.cache) read at the location; quote found
- status: verified

## w-helicity-soft-gluon-born-factor
- claim: In the O(alpha_s) real-emission rate of t -> b W g the infrared (soft-gluon) part factorizes into the Born tensor times a universal soft factor, the same for every W helicity, so soft gluons leave the helicity fractions unchanged; only hard emission (with the finite virtual parts) moves them. The O(alpha_s) corrections to the unnormalized rates (6-10%) are much larger than to the fractions (1-2%); the authors read the common sign of the rate corrections as an indication that they come mainly from real emission near the IR and collinear singularities (a statement about the rates, not the fractions).
- sources:
  - Fischer:2000kx, Sec. IV, p. 2: "In fact the soft gluon contribution factorizes into the Born term contribution Bµν and a universal soft gluon factor"
  - Fischer:2000kx, Sec. IV, p. 2: "Note that the tensor structure carrying the spin information of the produced W -boson has been factored"
  - Czarnecki:2010gb, p. 1: "Since only hard gluon emission can influence the helicity fractions"
  - Fischer:2000kx, Sec. VI, p. 4: "the radiative corrections to the normalized helicity rates are"
  - Fischer:1998gsa, p. 7: "This is an indication that the main contributions to the"
  - Fischer:1998gsa, p. 7: "radiative corrections come from the tree-diagrams from phase-space regions close"
- verified: 2026-12-11, arXiv PDF text (literature/.cache) read at the location; quote found
- status: verified

## w-helicity-lo-massive-b
- claim: At LO in t -> b W with m_b = 0, F_L : F_+ : F_- ≃ 0.7 : 0 : 0.3 (F_L longitudinal in this paper, m_W = 80.401 GeV, m_t = 172.8 GeV); a b pole mass of 4.8 GeV lowers F_L and raises F_- by about one per mil and gives F_+ below half a per mil.
- sources:
  - Czarnecki:2010gb, p. 1, after Eq. (1): "FL : F+ : F− ≃ 0.7 : 0 : 0.3."
  - Czarnecki:2010gb, p. 1: "For a pole mass of mb = 4.8 GeV"
  - Czarnecki:2010gb, p. 1: "The helicity fraction FL slightly decreases while F− increases, by about one per mil. The leakage into the transverse-plus fraction F+ is less than half per mil."
- verified: 2026-12-16, arXiv PDF text (and LaTeX source where noted) read at the location; quote found
- status: verified
- used-in: boostedV:notes/Vpol_tt_semi_AN

## w-helicity-atlas-cms-8tev-combination
- claim: The ATLAS+CMS combination of the W polarisation fractions in top decays at 8 TeV gives F0 = 0.693 ± 0.014 (longitudinal), FL = 0.315 ± 0.011 (left-handed) and, from unitarity, FR = −0.008 ± 0.007, in agreement with the SM (NNLO) prediction.
- sources:
  - CMS:2020ezf, Abstract, p. 1: "with longitudinal (F0 ), left-handed (FL ), or right-handed (FR ) polarizations. The resulting combined measurements of the polarization fractions are F0 = 0.693 ± 0.014 and FL = 0.315 ± 0.011."
  - CMS:2020ezf, Abstract, p. 1: "to be FR = −0.008 ± 0.007. These results are in agreement with the standard model"
- verified: 2026-12-16, PDF text of arXiv:2005.03799 (abstract; also Sec. 5 gives F0 = 0.693 ± 0.009 (stat+bkg) ± 0.011 (syst))
- status: verified
- used-in: boostedV:notes/Vpol_tt_semi_AN/app_literature.tex

## polarised-top-decay-structure-functions-nlo-nnlo
- claim: The angular distribution of the cascade decay of a polarised top quark, t(↑) → W+ + X_b followed by W+ → l+ ν (W analysed in its rest frame), is described by eight structure functions, three spin-independent and five spin-dependent; they are known at O(alpha_s) with a finite b mass in the zero-width approximation of the W, and at NNLO QCD for an on-shell W (helicity fractions, polar-angle asymmetries, azimuthal correlations). The QCD corrections populate helicity configurations not accessible at the Born level.
- sources:
  - Fischer:2001gp, Abstract, p. 1: "We calculate the full O(αs ) radiative corrections to the three spin independent and five spin dependent structure functions that describe the angular decay distribution in the decay of a polarized top quark"
  - Fischer:2001gp, Sec. 1, p. 3: "the radiative QCD corrections populate helicity configurations that are not accessible at the Born level."
  - Fischer:2001gp, Sec. 1, p. 4: "We mention that our calculations have been done in the zero width approximation of the W -boson."
  - Chen:2026gqv, Abstract, p. 1: "For an on-shell W boson, these angular distributions are determined by the complete set of eight helicity (polarization) structure functions that comprise three spin-independent and five spin-dependent functions"
  - Chen:2026gqv, Abstract, p. 1: "The results extend the existing next-to-leading-order predictions for these functions to NNLO and cover the W -boson helicity fractions, polar-angle asymmetries, and azimuthal correlations."
- verified: 2026-12-16, PDF texts of arXiv:hep-ph/0101322v3 (abstract, Sec. 1) and arXiv:2612.24399v1 (abstract)
- status: verified
- used-in: boostedV:notes/Vpol_tt_semi_AN/app_literature.tex

## wtb-polarised-top-eight-form-factors
- claim: The W spin density matrix in the decay of a polarised top quark (W helicity basis, top rest frame) is determined by eight form factors that are functions of the Wtb couplings; three are fixed by the width and the helicity fractions. For an unpolarised top (P = 0) the transverse and normal polarisation distributions are symmetric. SM tree-level transverse and normal fractions: F−T = 0.1718, F0T = 0.1487, F+T = 0.6794, F−N = 0.4256, F0N = 0.1487, F+N = 0.4256.
- sources:
  - Aguilar-Saavedra:2010ljg, Sec. 1, p. 2: "the density matrix for a polarised top quark decay is determined by eight form factors which are functions of the W tb couplings"
  - Aguilar-Saavedra:2010ljg, Sec. 7, PDF p. 30: "three are determined by the total top width and the W helicity fractions, measurable"
  - Aguilar-Saavedra:2010ljg, Sec. 3, PDF p. 11: "For an unpolarised top quark (P = 0) the resulting distributions are symmetric"
  - Aguilar-Saavedra:2010ljg, Sec. 3, PDF p. 8: "values in the SM are F−T = 0.1718, F0T = 0.1487, F+T = 0.6794, and F−N = 0.4256, F0N = 0.1487, F+N = 0.4256."
- verified: 2026-12-16, PDF text of arXiv:1005.5382 (Sec. 1, 3, 7)
- status: verified
- used-in: boostedV:notes/Vpol_tt_semi_AN/app_literature.tex
