# parton-shower-spin

## atlas-entanglement-herwig-dipole
- claim: ATLAS (arXiv:2311.07288, App. A.6, Fig. 4b): Herwig 7 at LO with the dipole shower and with the angular-ordered shower give particle-level cos(phi) distributions (leptons in their top rest frames, m_tt < 380 GeV) that differ by up to 6%; ATLAS attributes the Pythia-Herwig difference mainly to the shower ordering, without a further mechanism. Fig. 4 shows the ratios as Pred./Pythia (a) and Pred./Dipole (b) with the angular-ordered Herwig as the prediction, both of the same shape, so the Herwig dipole sample lies with Pythia and the angular-ordered shower is the one that differs.
- sources:
  - ATLAS:2023fsd, App. A.6 and Fig. 4: "A difference of up to 6% is observed when examining the ratio of Powheg+Herwig to Powheg+Pythia distributions. The same behavior is observed when comparing the two different showering orders for Herwig."
  - ATLAS:2023fsd, App. A.6: "implies that the ordering of the shower is the main cause of the observed differences"
  - ATLAS:2023fsd, Fig. 4 caption: "Figure (a) compares events simulated with Powheg Box which are interfaced with either Pythia (red line, pT-ordered dipole shower) or Herwig (blue line, angular-ordered shower) while figure (b) compares events simulated with Herwig using either a dipole-ordered shower (red line) or an angular-ordered shower (blue line)."
- verified: 2026-12-16, PDF text read at App. A.6 and the Fig. 4 caption; Fig. 4 viewed as an image (PDF p. 26: ratio axes Pred./Pythia and Pred./Dipole, blue above 1 at cos phi = -1 and below 1 at +1 in both) (herwig-dipole)
- status: verified

## herwig-top-decay-shower-recoil
- claim: In Herwig 7 top decays (t → b f f' via the 3-body matrix element), the angular-ordered shower absorbs the recoil of emissions such that the component perpendicular to the W direction in the top rest frame goes to the b quark and the parallel component to the W, with hard and soft matrix-element corrections; the dipole shower keeps the top momentum and absorbs the recoil of decay-dipole splittings by a Lorentz transformation of all outgoing decay products except the emitter, applies a POWHEG-type first emission by default, and afterwards boosts the W decay products to conserve momentum.
- sources:
  - Cormier:2018tog, Sec. 4.1, p. 9 (PDF p. 8): "recoil from any shower emissions in this case is absorbed such that any recoil perpendicular to the direction of the W boson in the top rest frame is absorbed by the bottom quark, while the remaining component parallel to the W boson direction is absorbed by the W boson."
  - Cormier:2018tog, Sec. 4.1, p. 9 (PDF p. 8): "in Herwig 7 we apply both a hard matrix-element correction, to fill the ‘dead-zone’"
  - Cormier:2018tog, Sec. 4, p. 9 (PDF p. 8): "This is switched on by default in the dipole shower whereas the angular-ordered shower uses a matrix-element correction by default."
  - Cormier:2018tog, Sec. 4.2.2, p. 10 (PDF p. 10): "is absorbed by all outgoing particles from the top decay system, except for the emitter and the new emission."
  - Cormier:2018tog, Sec. 4.2.2, p. 10 (PDF p. 10): "is absorbed through the application of an appropriate Lorentz transformation to the recoil system rather than by a single spectator parton."
  - Cormier:2018tog, Sec. 4.2.1, p. 9 (PDF p. 9): "Splittings from decay dipoles and the reshuffling procedure can modify the momentum of the W-boson from the value set in the 3-body decay of the top-quark."
- verified: 2026-12-16, PDF text of arXiv:1810.06493v1, Sec. 4, 4.1, 4.2.1, 4.2.2 (two-column text; paragraph membership checked against the section headings)
- status: verified
- used-in: boostedV:notes/Vpol_tt_semi_AN/app_literature.tex, boostedV:notes/Vpol_tt_semi_AN/app_issues.tex

## pythia-resonance-decay-mec-and-top-recoil
- claim: Pythia corrects the first gluon emission in resonance decays a → bc to the first-order a → bcg matrix element; the matrix elements cover t → bW+ (Norrbin and Sjöstrand). In t → bW the b uses the W as recoiler, a unique choice for the first emission; after a gluon emission the default lets the gluon end recoil against the b (Pythia 8.3 manual).
- sources:
  - Norrbin:2000uu, Abstract, p. 1: "An existing shower algorithm is extended to take into account the process-dependent mass, spin and parity effects, as given by the matrix element calculations."
  - Norrbin:2000uu, Sec. 1, p. 1-2: "t → bW+ , and various supersymmetric reactions."
  - Bierlich:2022pfr, Sec. 4.1.3, p. 76: "Matrix-element corrections One key capability is the first-order correction to resonance decays"
  - Bierlich:2022pfr, Sec. 4.1.2, p. 75: "Another set of problems occurs in the decays of coloured resonances, say t → bW."
  - Bierlich:2022pfr, Sec. 4.1.2, p. 76: "conserve momentum-energy, the b uses the W as a recoiler, and this choice is unique."
  - Bierlich:2022pfr, Sec. 4.1.2, p. 76: "former could give unphysical radiation patterns, so the latter is chosen by default, although it is"
- verified: 2026-12-16, PDF texts of arXiv:hep-ph/0010012 (abstract, Sec. 1) and arXiv:2203.11601 (Sec. 4.1.2-4.1.3, printed pp. 75-76)
- status: verified
- used-in: boostedV:notes/Vpol_tt_semi_AN/app_literature.tex

## herwig73-dot-product-recoil-default
- claim: Herwig 7.3's shower changes concern the angular-ordered shower (electroweak radiation, the recoil scheme); the dot-product preserving recoil scheme is the default for ISR and FSR from 7.3 on.
- sources:
  - Bewick:2023tfi, Sec. 2, PDF p. 2: "improving the method by which partons’ kinematics are reconstructed at the end of the shower (the recoil scheme)."
  - Bewick:2023tfi, Sec. 2, PDF p. 2: "preserving scheme is now the default for both ISR and FSR."
- verified: 2026-12-16, PDF text of arXiv:2312.05175, Sec. 2
- status: verified
- used-in: boostedV:notes/Vpol_tt_semi_AN/app_literature.tex

## atlas-shower-reshuffling-distorts-cos-theta-star
- claim: In the ATLAS 13 TeV dilepton W-helicity measurement, the MC-truth cos theta* follows the quadratic form exactly at matrix-element level, but the four-momentum reshuffling of the parton shower distorts it at a few per mille; the MC truth is therefore reweighted to the NNLO fractions.
- sources:
  - ATLAS:2022rms, Sec. 6, p. 9: "The formula is followed exactly at the matrixelement level, but the four-momentum-reshuffling in the parton shower generator distorts the distribution at a few per mille level."
  - ATLAS:2022rms, Sec. 6, p. 9: "To circumvent this problem and construct MC samples with well-defined true helicity fractions"
- verified: 2026-12-16, PDF text of arXiv:2209.14903, Sec. 6
- status: verified
- used-in: boostedV:notes/Vpol_tt_semi_AN/app_literature.tex

## herwig-dipole-on-shell-coloured-only
- claim: In Herwig 7 (as described in 2018), the angular-ordered shower can handle off-shell coloured particles, while the dipole shower can only deal with on-shell coloured particles; in the studies with the dipole shower the top width is set to zero in the hard process.
- sources:
  - Cormier:2018tog, Sec. 4, p. 9 (PDF p. 8): "the angular-ordered shower can handle off-shell coloured particles, the dipole shower can currently only deal with on-shell coloured particles"
  - Cormier:2018tog, Sec. 4, p. 9 (PDF p. 8): "hard process the top width is set to zero, as we could otherwise not treat it as an on-shell particle at the level of"
- verified: 2026-12-16, PDF text of arXiv:1810.06493v1, Sec. 4 (introduction of the section)
- status: verified
- used-in: boostedV:notes/Vpol_tt_semi_AN/app_literature.tex, boostedV:notes/Vpol_tt_semi_AN/app_issues.tex
