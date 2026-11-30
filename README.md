# Curved Vapor-Shell Petal Magnetometers with Folded Beams and Helmet-Wide Modulation for MEG

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Quantum Advantage Applications](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=quantum-advantage-applications)

---

### Why We Invented This Technology
Wearable quantum brain scanners (optically pumped magnetometer MEG) could bring seizure-focus mapping to people with drug-resistant epilepsy, roughly 15 million of the ~50 million people with epilepsy worldwide (the 30% share is my estimate, not from the search). Only about 200-400 whole-head MEG systems exist, and sensor-level rights sit with a handful of holders (QuSpin, FieldLine, MAG4Health, Sandia), with system-level shielding IP at Nottingham/Cerca. Those who suffer are surgical candidates, especially children and patients in low- and middle-income countries, who face years of uncontrolled seizures, injury and elevated mortality while a scan stays out of reach at about $1.4M per OPM system versus $3.5M for cryogenic ones. Honest sizing: only a fraction of patients would warrant a scan, the search found no patent landscape or patent numbers, and patents are one barrier alongside shielded-room cost and clinical expertise.

### The Innovation
## Abstract
Commercial OPM-MEG repeats a laser, vapor cell, heater, coil set and controller in every sensor. This concept replaces that with about seven curved, double-walled glass "petal" cells that together cover the scalp. Each petal is one continuous rubidium vapor volume, and 30-plus channels per petal are defined purely by fiber-fed beams. Every beam enters obliquely, folds off a non-conductive second-surface mirror on the head-side wall, and is read by one photodiode. Three helmet-wide modulation tones turn each folded beam into a triaxial channel, so no per-channel coils are needed. A coupled thermal–optical–spin–magnetostatic model supplies calibration. The design target is 200-plus triaxial channels from commodity glass, a few lasers and shared electronics.

## Background & Prior Work
Zero-field OPMs descend from the parametric-resonance work of Dupont-Roc et al. (1969) and compact single-beam heads (Shah & Wakai 2013). Shared-cell multichannel sensing is established: Xia et al. (2006) recorded MEG from one large flat cell with a photodiode array. Sandia's US 9995800 splits beams with a diffractive element into separate regions of one flat cell. US 11105865 tiles 25 flat modules of 16 sensing volumes into a helmet. A 2025 EPJ Quantum Technology paper images one wide beam onto a 4×4 array. A 2023 Sensors paper obtains three-axis sensing from one beam reflected inside a 5 mm triangular cell. Whole-array calibration with shield-mounted coils is published (Iivanainen et al.).

All of these use flat cells or discrete heads and keep field control on the module. The search found no head-conformal curved shared cell with obliquely folded beams and helmet-level modulation.

## Competitive Landscape & Strategic Edge
QuSpin, FieldLine, Cerca Magnetics, Mag4Health and Kernel all sell or build systems from discrete or small modular sensors, so cost scales with channel count. The blind spot is the assumption that MEG must be wearable to be useful. Presurgical interictal mapping is already done, and reimbursed, with rigid SQUID helmets. Giving up wearability lets the cell become a large passive glass part and lets coils, heaters and lasers be shared across the helmet. Sensor cost then scales with petal count, not channel count. Crosstalk between neighbouring on-board coils disappears because modulation is one designed global field. A recent bioRxiv preprint argues that large flat modules seat poorly on the head; curved petals address that directly.

## Core Concept
**Petal cells.** The helmet uses seven sealed borosilicate petals, one crown and six side gores. Each is formed from two slumped curved plates with 80–120 mm radius of curvature and 1.5–2 mm walls, frit- or flame-sealed at the rim. The vapor gap is 2–3 mm and each petal covers 100–160 cm². The fill is Rb (natural or ⁸⁷Rb) with 0.5–1 amagat N₂ as buffer and quench gas. A side-stem reservoir is held 3–5 K cooler than the windows so metal condenses there. Operation at 120–130 °C gives a Rb density of about 2–3.5×10¹³ cm⁻³ from the vapor-pressure curve. The estimated spin-exchange rate is about 2×10⁴ s⁻¹, which keeps the vapor in the SERF regime. Petals ride on radial spokes with ±15 mm travel and are locked per patient. The frame is fixed to the chair or bed.

**Folded-beam channels.** Each channel is a circularly polarized 795 nm (D1) beam, 2–3 mm in diameter and 0.5–2 mW, delivered by polarization-maintaining fiber or a fan-out element. It enters through a small coupling prism bonded to the outer wall, at θ = 40–55° to the local normal inside the vapor. It crosses the gap, passes through the inner wall, and reflects from an all-dielectric mirror coated on that wall's head-side face. The mirror is non-conductive, so it adds no Johnson noise, and it never touches alkali. The beam recrosses the gap displaced by about 2g·tanθ, roughly 5–8 mm, and lands on a photodiode on the outer wall. Unpolarised optical depth over the 6–9 mm folded path is about 5–10 (estimate), bleached by pumping. The estimated spin diffusion length is under 0.5 mm, so the two legs and neighbouring channels are independent sensing volumes. Channel pitch is 15–20 mm, about 32 channels per petal and about 224 in total. The layout is set by optics alone and can be changed without touching the cell.

**Helmet-wide modulation and vector recovery.** Three orthogonal coil pairs on the helmet former apply modulation tones along room axes m₁, m₂, m₃. The tones are distinct frequencies between 500 and 1000 Hz, with amplitude of about 70–150 nT for a modulation index near 1 (estimate). Leg 1 is pumped along p₁ = −n·cosθ + t₁·sinθ and leg 2 along p₂ = −n·cosθ − t₁·sinθ, where n is the local normal and t₁ the in-plane tangent. To first order near zero field, the photocurrent demodulated at tone j is

S_cj = g_c · (M_c m_j) · B(r_c), with M_c = Σᵢ wᵢ (I − pᵢpᵢᵀ).

For equal leg weights, M_c has eigenvalues 2sin²θ along n, 2cos²θ along t₁ and 2 along t₂. It is therefore invertible for any oblique angle, and the three tones return the full field vector per channel. At θ = 45° the weights are 1:1:2. At normal incidence the radial weight is zero, which is why the fold must be oblique. Radial fields carry most MEG information.

**Global nulling.** With no per-channel coils, the static field must be held within about ±1 nT over the helmet. A 15-coil set generating interior solid harmonics up to l = 3 sits on the same former. Every millisecond the roughly 670 measured components are fitted to those harmonics. Integrators with under 3 Hz bandwidth drive the coils. This is below the spike band, so brain signals are not cancelled.

**Thermal stack.** Bifilar high-resistivity heater traces run on the outer wall between beam ports and are driven at 100 kHz or above. On the head side sit 4 mm of silica aerogel, a 2 mm air channel and a 1 mm liner. Inward flux is about kΔT/d = 0.02 × 90 / 0.004 ≈ 450 W/m², or about 40 W over 0.09 m². Roughly 4 L/s of air with an 8 K rise removes it, keeping the liner at or below 41 °C. The vapor-to-scalp distance is about 10 mm (estimate).

**Multiphysics twin and calibration.** One coupled model links three parts:
- **Thermal:** conduction and convection give wall temperature and hence density n(r).
- **Optical–spin:** Beer–Lambert propagation with Bloch equations and diffusion gives the leg weights wᵢ and gain g_c.
- **Magnetic:** a magnetostatic and eddy-current model of the coils inside the shield gives m_j(r_c).

The model is fitted in situ from DC photocurrents, second-harmonic amplitudes, and responses to pilot tones on the 15 harmonic coils. It outputs a 3×3 calibration tensor per channel and flags drift.

**Light and electronics.** Three to five 100 mW-class DBR diodes, or one amplified source, feed the array. A reference photodiode per petal allows intensity-noise subtraction. Sampling is simultaneous at 10 kS/s or more with FPGA lock-in demodulation. The design target is 15–30 fT/√Hz per axis, to be validated.

**Optional embodiment.** A monolithic double-walled dome could replace the petals. It carries higher risk in fragility, head fit and alkali distribution.

## Physics & Logical Feasibility
Each element uses established physics: zero-field parametric resonance, spin localisation by buffer gas, and shared-cell multichannel readout. The sensing-matrix result follows from the fact that a field along the pump axis is invisible at first order, so each leg senses the modulation direction projected perpendicular to its own pump. The estimated spin-projection limit for a 0.05 cm³ channel is below 1 fT/√Hz, so the target leaves margin for technical noise. The modulation precession rate, about 3–6×10³ rad/s, stays below the spin-exchange rate. The modulation amplitude is over two orders of magnitude below ICNIRP 2010 public reference levels at 1 kHz.

Critical assumptions are:
- shield residual field of about 20 nT or less with modest gradients, so that l ≤ 3 nulling suffices;
- mirror s–p retardance small enough to keep the return leg usefully circular, with any imbalance absorbed into wᵢ;
- acceptable multi-tone cross-terms after calibration.

## Implementation Readiness & Key Constraints
The roadmap has three phases:
- **Months 0–12:** build one flat-then-curved petal with eight folded channels in a benchtop shield. Verify the eigenvalue ratios against θ, the noise, and the tone crosstalk.
- **Months 12–30:** build the seven-petal helmet, harmonic coils and twin-based calibration. Run phantom and healthy-volunteer evoked-field tests in an existing shielded room.
- **Months 30–54:** compare against SQUID-MEG in epilepsy patients and prepare regulatory submission along the existing MEG device pathway, covering IEC 60601-1 electrical and thermal safety and IEC 60825-1 for the enclosed laser.

Estimated development cost is $10–15M, well under the ceiling.

Dependencies are slumped-glass cell fabrication with leak-tight rim seals, low-retardance dielectric coatings on curved glass, uniform alkali distribution, and fiber fan-out that preserves polarization.

## Utility & Purpose
The concept targets the channel-count cost floor that keeps MEG out of most epilepsy centres. Removing per-sensor lasers, coils, heaters and controllers could cut sensor-subsystem cost by an order of magnitude (estimate), while delivering denser, triaxial sampling than a 30-sensor starter array. Immediate users are epilepsy surgery programmes that lack MEG, paediatric centres via smaller petal sets, and existing SQUID sites facing helium and replacement costs. The rigid format matches established interictal recording protocols and reimbursement practice. Open publication lets regional manufacturers build petals from commodity glass and telecom-style photonics without sensor-supplier dependence.

## Potential Applications & Impact
Beyond presurgical spike localisation, the same petals serve evoked-field functional mapping before tumour surgery and research MEG. Reshaped petals could support fetal or adult magnetocardiography and peripheral-nerve or spinal-cord recordings. Because channels are defined optically, a site can trade channel count for sensitivity, or concentrate channels over a suspected focus, without new hardware.

Wider effects include a reference architecture for large-area atomic sensing, such as magnetic imaging of batteries or low-field MRI detection. The work would also yield openly documented multiphysics calibration methods for any shared-cell quantum sensor. A low-cost rigid system would complement wearable OPM arrays, which remain preferable when movement tolerance matters.

## Market/Adoption Feasibility (If Applicable)
The estimated sensor-subsystem bill of materials is $40–80K for about 224 triaxial channels: glass petals, a few DBR lasers, photodiode arrays, coils and FPGA electronics. This compares with roughly $230–245K for 30 commercial sensors. Shielding remains the largest residual cost. The design is compatible with installed SQUID-era rooms and newer lightweight rooms. Barriers are clinical validation, glass-cell manufacturing yield, and service infrastructure. Enabling factors are mature 795 nm laser supply, commodity multichannel converters, established glass slumping and frit sealing, and published coil-based calibration methods.

## Risk & Counterarguments
- **Field uniformity.** Without per-channel nulling, uncorrected high-order gradients cause cross-axis projection errors and gain drift. Mitigation is higher-order coils or sparse trim coils per petal.
- **Tone crosstalk.** Three-tone crosstalk may exceed what calibration can remove; published single-beam triaxial designs report similar issues.
- **Thermal and mechanical safety.** Hot glass near the head requires containment liners and interlocks.
- **Lost wearability.** The rigid format gives up movement tolerance and seizure-time recording.
- **Standoff.** The 10 mm standoff erodes some on-scalp signal advantage.
- **Patents.** Existing multichannel-cell patents may overlap in part. No freedom-to-operate analysis has been done.
- **Clinical equivalence.** Equivalence to SQUID-MEG is unproven.

## Open Questions & Future Research Directions
- What incidence angle and leg weighting give the best radial sensitivity for acceptable channel footprint?
- How far can density and gap be reduced to lower operating temperature and standoff?
- Can low-retardance mirrors be coated reliably on slumped glass, or is a patterned-metal alternative needed?
- Does the twin predict calibration tensors well enough to shorten pilot-tone calibration?
- What harmonic order does nulling need in lightweight shields?
- Can paraffin-free anti-relaxation strategies or Cs fills reduce heat load?
- How do monolithic domes compare with petals in yield and fit?
- Can petals be made thin enough for a partially wearable variant?

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is [US 9995800](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9995800) (many beams in one flat cell), [US 11105865](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11105865) (flat multi-volume modules tiled into a helmet), and the [2023 reflected-beam triaxial sensor](https://doi.org/10.3390/s23063148). The individual principles are therefore known. Three things are new:
- a curved, head-conformal continuous vapor shell whose channels are V-folded oblique beams off a non-conductive second-surface mirror;
- helmet-wide modulation tones in place of per-channel coils, with the stated sensing-matrix relation for vector recovery;
- thermal–optical–spin–magnetostatic co-calibration of that architecture.

Three searches found no such combination, but they were not exhaustive.

## References & Prior Art Checks
From recall:
- Dupont-Roc, Haroche, Cohen-Tannoudji, Phys. Lett. A 28, 638 (1969).
- Xia, Ben-Amar Baranga, Hoffman, Romalis, Appl. Phys. Lett. 89, 211104 (2006).
- Shah & Wakai, Phys. Med. Biol. 58 (2013).
- Holmes et al., NeuroImage 181 (2018).
- Boto et al., NeuroImage 252 (2022).

Found by search:
- [US 9995800](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9995800)
- [US 11105865](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11105865)
- [Sensors 2023 single-beam three-axis magnetometer](https://doi.org/10.3390/s23063148)
- [EPJ Quantum Technology 2025 multi-channel zero-field OPM](https://link.springer.com/article/10.1140/epjqt/s40507-025-00400-y)
- [Iivanainen et al., coil-based calibration](https://pmc.ncbi.nlm.nih.gov/articles/PMC9024658/)
- [Modular arrays preprint, bioRxiv 2026](https://www.biorxiv.org/content/10.64898/2026.08.19.745485v1.full)

**Prior art searched:**
1. "single shared vapor cell conformal curved helmet multi-channel optically pumped magnetometer MEG many beams one cell photodiode array". Used: US 9995800, US 11105865, the EPJ QT 2025 paper, [AIP Advances 2018](https://pubs.aip.org/aip/adv/article/8/12/125028/127701/Magnetoencephalography-using-a-compact) and [OSTI 1429765](https://www.osti.gov/servlets/purl/1429765).
2. "single-beam triaxial SERF magnetometer oblique incidence reflected beam two pump directions three modulation frequencies vector measurement". Used: Sensors 2023, [J. Phys. D 2022](https://iopscience.iop.org/article/10.1088/1361-6463/ac9cea) and the [Measurement 2023 crosstalk analysis](https://www.sciencedirect.com/science/article/abs/pii/S026322412300725X).
3. "curved OR "helmet-shaped" OR "head-conformal" alkali vapor cell shell optically pumped magnetometer MEG array global modulation coil shared across sensors no on-board coils". Used: Iivanainen et al., the bioRxiv 2026 preprint and [arXiv 2312.14623](https://arxiv.org/pdf/2312.14623).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/curved-vapor-shell-petal-magnetometers-with-folded-beams-and-helmet-wide-modulation-for-meg)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-curved-vapor-shell-petal-magnetometers-with-folded-beams-and-helmet-wide-modulation-for-meg)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-curved-vapor-shell-petal-magnetometers-with-folded-beams-and-helmet-wide-modulation-for-meg)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Curved-Vapor-Shell-Petal-Magnetometers-with-Folded-Beams-and-Helmet-Wide-Modulation-for-MEG.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Implementation-Guide-Curved-Vapor-Shell-Petal-Magnetometers-with-Folded-Beams-and-Helmet-Wi.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Industry-Impact-Report-Curved-Vapor-Shell-Petal-Magnetometers-with-Folded-Beams-and-Helmet-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/p-TTPamG7P0mWHsfoiQFcjv7TfL1SCECdwX_VbzEjjg)
- [View Implementation Guide on Arweave](https://arweave.net/prO_hCwZI8ZXnI8hJRX_I0ef5rc3cPVmv1l5dvb9cDE)

**Suggested Citation:**
> Unpatentable.org (2026). *Curved Vapor-Shell Petal Magnetometers with Folded Beams and Helmet-Wide Modulation for MEG.* Defensive Publication Series.
> https://unpatentable.org/innovation/curved-vapor-shell-petal-magnetometers-with-folded-beams-and-helmet-wide-modulation-for-meg

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Quantum Advantage Applications",
  "published": "2026-11-30",
  "arweave_main_tx": "p-TTPamG7P0mWHsfoiQFcjv7TfL1SCECdwX_VbzEjjg",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "prO_hCwZI8ZXnI8hJRX_I0ef5rc3cPVmv1l5dvb9cDE",
  "value_unlocked": "$31B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
