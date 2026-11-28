# Mesh-Void Fibre Screening with Haul-Cycle Token Signalling for Disaster Rubble Clearance

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Construction & Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure)
**Subdomain:** [Disaster-Zone Operations](https://unpatentable.org/innovation/?domain=construction-infrastructure&subdomain=disaster-zone-operations)

---

### Why We Invented This Technology
The false assumption is that toxic dust from disaster rubble is an unavoidable by-product of clearing it, and that hazards like asbestos can only be identified days later by a laboratory, so crews dig, load and dump blind. After the 2023 Türkiye earthquakes (UNDP estimate: 116–210 million tonnes of debris), personal samplers on search-and-rescue workers recorded about 31 mg/m³ of respirable dust, masks were rare at dump sites, and a DW investigation found asbestos in all 16 of its Hatay samples, although a separate short study found asbestos-like particles in only 2 of 20. Those who suffer are tens of thousands of debris workers and several hundred thousand to a few million residents living beside rubble and dumps per major event; the harm is silicosis, asbestosis, lung cancer and mesothelioma appearing 10–40 years later, and no cohort study has yet measured the real toll. Low-cost optical particle sensing, field-portable fibre identification and engineered binding or wetting agents now make it plausible to detect and suppress hazardous dust at the bucket and truck in real time, and doing nothing repeats the long-tail disease burden seen after the World Trade Center collapse in every large urban disaster.

### The Innovation
## Abstract
This concept gives rubble-clearance crews a presumptive airborne-fibre result within one truck haul cycle, without a laboratory or research microscope. A respirable cyclone certifies that sampled particles are aerodynamically thin. A 500-mesh stainless coupon then retains only particles longer than its 25 µm apertures in the open voids, and a phone dark-field reader counts bright lines crossing those voids. Long-thin morphology is therefore established by transport physics, not by optical resolution. Each coupon travels with a load ticket to the tally tower. The returning truck carries a railway-style aspect token that sets the wetting, respirator and routing regime at the loading face. The token system fails safe to the most restrictive regime.

## Background & Prior Work
Airborne asbestos is normally confirmed by phase-contrast counting on membrane filters (NIOSH 7400; OSHA 29 CFR 1910.1001), which needs a trained analyst and a phase-contrast microscope. A Japanese group reports on-site fluorescence microscopy using asbestos-binding proteins, giving results in about an hour, but it requires reagents, a fluorescence microscope and manual counting. A magnetic-alignment light-scattering monitor (ALERT, recalled, not verified by search) is costly. NIOSH researchers (Ku, Deye, Turkevich 2014; Ku & Deye 2019) showed that nylon mesh screens of 10–60 µm collect airborne fibres by interception according to length. They used the screens as laboratory length classifiers, and found a single screen removes long fibres incompletely. FEMA 327 load tickets track every truckload but carry no hazard information. Dust plans using nephelometers trigger on mass, not fibres.

No prior work found uses the open apertures of a mesh as a zero-background detection field, or returns a fibre result to the loading face through the haul circuit.

## Competitive Landscape & Strategic Edge
Instrument vendors (TSI, Trolex, Aeroqual) sell real-time mass monitors that cannot see fibres. Laboratories and automated-counting firms optimise accuracy per sample, not time-to-decision in a zone without power or data links. Fluorescence kits depend on proprietary probes. The blind spot is that field screening does not need mineral identity. It needs a fast, conservative "long-thin fibres present" signal tied to an action, the same two-tier logic as roadside breath screening followed by evidential testing. A second blind spot is that debris operations already run a reliable physical information loop, the truck circuit with tickets and a tower, which nobody uses for hazard feedback. Consumables here are commodity mesh and standard cassettes, so there is no vendor lock-in.

## Core Concept
**Principle.** Hazardous fibres are defined by shape: thin (under 3 µm) and long. Microscopy proves shape optically, which demands high numerical aperture and skill. This design proves shape physically in two steps, then uses low-grade optics only to detect presence.

1. *Aerodynamic thinness.* A 10-mm nylon cyclone at 1.7 L/min (50% cut at 4 µm aerodynamic diameter) rejects compact grit, hair, textile and most glass-wool fibres. Using the Stöber-type relation d_ae ≈ 1.3·ρ^½·d·β^⅙ (β is aspect ratio), a mineral fibre of density 2.6 g/cm³ and β of 10–100 has d_ae of roughly 3–4.5 times its diameter. Fibres that pass are therefore predominantly about 1–1.5 µm or thinner (estimate).
2. *Geometric length.* Classified air passes through a woven 500-mesh stainless coupon (25 µm wire, about 25 µm aperture, 50.8 µm pitch, about 25% open area). Compact particles either follow streamlines through the apertures or impact on wire faces. Only an object longer than the features it touches can remain visible inside a void, pinned to one wire edge or bridging two.

The void is empty air, so a pinned fibre has no substrate behind it. Under oblique dark-field light even a sub-resolution fibre scatters as a bright line on black, which is the ultramicroscope principle.

**Sampler.** A battery pump, cyclone and modified 37-mm cassette are mounted on a post at 1.5 m, 5–10 m downwind of the loading face, with a ribbon windsock for placement. Inside the cassette, the mesh coupon sits in a 35-mm slide-style frame with an exposed diameter of 9 mm (64 mm², about 24,600 apertures). A standard 5 µm PVC backup filter follows it.

- Face velocity is 0.44 m/s (2.83×10⁻⁵ m³/s over 6.36×10⁻⁵ m²).
- The Stokes number on the wire is about 0.9 for 4 µm particles (τ = 4.9×10⁻⁵ s) and about 0.06 for 1 µm particles. Coarse respirable dust therefore loads the wire faces and fine dust passes to the backup filter.
- A 16 mm exposed-diameter variant (0.14 m/s) is specified for calibration trials, since lower velocity should favour broadside interception.
- An optional 3 mm central blocking disc upstream follows the Ku et al. finding that centrally blocked configurations retain long fibres better.
- Coupons are heat-tinted or black-oxide finished to suppress wire glare. They are single-use, at an estimated cost under $0.50.

**Reader and algorithm.** The reader is a printed, flocked black box that holds the slide against a phone fitted with a reversed phone-camera lens. This is a published approach (Switz et al. 2014) giving roughly 1:1 imaging at about 1.5 µm per pixel, resolution under 5 µm, over about 10 mm². Four white LEDs sit at 65–75° from the optical axis. Three fields (about 30 mm², imaged fraction f_img ≈ 0.47) are captured at bracketed exposures. The processing steps are:

1. Find the lattice with a 2-D FFT and mask the wires, dilated by 3 µm.
2. Threshold void pixels at the blank-void mean plus 5σ.
3. Label connected components.
4. Keep components with major axis of 10 µm or more, aspect ratio of 5 or more, apparent width of 6 µm or less, and at least one end touching a wire edge. A component touching two edges is a "bridge".
5. Compute the fibre index F = (N_s − N_b)/(f_img·V) in features per litre. N_s is the sample count, N_b the lot-blank count and V = Q·t.
6. Compute the dust index D = (I_wire − I_wire,blank)/I_ref. This is mean wire-face scatter normalised to a white reference patch on the frame, and is proportional to sub-monolayer particle coverage.

Read time is intended to be under 2 minutes with no judgement by the clerk.

**Sensitivity (design estimate, not a test result).** A 30-minute block samples 51 L, which meets OSHA's suggested 48 L for excursion checks. At 0.1 f/cc, about 5,100 countable fibres reach the coupon. Assume 5% are 25 µm or longer and 10% of those are retained visibly; both figures are assumptions to be calibrated. That leaves about 25 features on the coupon and about 12 in the imaged area. At 1 f/cc the imaged count is about 120. The provisional RED trigger is N_s ≥ max(8, N_b + 3√N_b). The calibration constant K = F/C_PCM must be fitted in side-by-side runs against NIOSH 7400.

**Haul-cycle token signalling.** Clearance is divided into blocks of 30 minutes or 3–6 trucks.

1. At block end the loading-site monitor swaps the coupon, seals the slide in a pouch and staples it to the next truck's load ticket.
2. The tower clerk reads it and the app binds the result to the ticket number.
3. The clerk hands the driver a numbered aspect plate, 300 mm and retroreflective.
4. The driver hangs the plate on the face signal post on return.

The aspects are:

- **GREEN:** baseline controls of pre-wetting and respirators. These are never relaxed.
- **AMBER:** dust index above the site trigger. Wetting rate is doubled and bucket drop height is limited to the truck-bed rim.
- **RED:** fibre-positive. The asbestos regime applies: saturation wetting, P3/P100 respirators, public exclusion downwind, covered and placarded loads, and routing to a dedicated cell.

A missing or out-of-sequence token is treated as RED, following the railway rule that absence of a signal is the most restrictive aspect. Latency is block time plus haul time plus read time, typically 45–90 minutes. Red coupons and backup filters are kept as evidential samples for later TEM, PLM or silica analysis under the ticket's chain of custody. This builds a ledger of exposure by site, contractor and block.

**Optional embodiments.**
- *Ashing.* Heating the steel coupon to 450–480 °C for 2 minutes on a butane-heated block, checked with a temperature crayon, removes cellulose, cobweb and polymer fibres before a second read. The risk is that fibres dislodge and temperature control is poor.
- *Engine-vacuum drive.* The sampler could be driven from an excavator air-cleaner restriction port. Flow would be uncontrolled, so this is a ranking-only variant.

## Physics & Logical Feasibility
Every step uses established aerosol mechanics. Cyclone classification is standard (NIOSH 0600). Length-dependent interception on mesh screens is experimentally documented by Ku et al. Dark-field detection of sub-wavelength scatterers is classical. Mass and flow are consistent: 1.7 L/min through 64 mm² gives 0.44 m/s. At 5 mg/m³ respirable dust, 51 L carries about 0.26 mg, far below the loading needed to occlude 25 µm apertures.

Critical assumptions:

- Enough long fibres are retained in visible orientations. Published single-screen efficiency is incomplete, and some fibres will hang along the optical axis. The method therefore requires an empirical calibration constant and cannot rely on a first-principles count.
- The screen is morphological, not mineralogical. Gypsum needles, erionite, ceramic fibres and fibrillated cellulose can register.
- A negative result does not exclude short fibres.

## Implementation Readiness & Key Constraints
The estimated budget is under $50,000:

- Reader and cassette-insert prototypes: about $4,000.
- Phone app using classical image processing with no cloud dependency: about $15,000.
- Chamber calibration at an accredited fibre laboratory, using glass microfibre surrogates and then reference chrysotile and amosite: about $18,000.
- Field pilot with paired NIOSH 7400 samples: about $10,000.
- Consumables: about $3,000.

Milestones are a bench retention-and-visibility study by month 4, a threshold lock and blank characterisation by month 7, and a pilot on an active demolition or debris site by month 12.

Dependencies are an asbestos-licensed laboratory partner, coupon lot quality (aperture uniformity and cleanliness), and adoption by a debris-monitoring authority. The main challenges are glare control on wires, variability in mesh blanks, humidity-caked dust, and sampler placement relative to shifting wind.

## Utility & Purpose
The system converts an invisible, days-delayed hazard into a three-aspect signal that arrives while the same rubble pile is still being loaded. The beneficiaries are:

- Excavator operators, truck drivers and labourers.
- Displaced families camped downwind.
- Landfill workers receiving loads.
- Health authorities, who gain a ticket-indexed exposure record where today none exists.

It targets scarce water and respirators at the blocks that most need them. It also separates presumptive asbestos loads at the dump, which protects later recycling of clean rubble.

## Potential Applications & Impact
Immediate uses are earthquake, cyclone, conflict and wildfire debris removal, informal demolition in countries with legacy asbestos-cement roofing, and screening before crushing at rubble-recycling plants.

The mesh-void principle generalises to any long-thin aerosol. Examples are erionite in Cappadocian soils, refractory ceramic fibre during furnace demolition, and carbon-nanotube or nanofibre handling. In each, the cut size and mesh aperture are tuned to the hazard.

Longer term, a ticket-linked exposure ledger gives epidemiologists denominators for post-disaster lung disease and gives regulators an enforceable, low-cost verification point. An open coupon-and-reader format could become a humanitarian standard alongside INSARAG building markings. This would move hazard confirmation from distant laboratories to the tally tower, with laboratories reserved for evidential confirmation.

## Market/Adoption Feasibility (If Applicable)
A field kit is estimated at under $600: a personal pump at $150–300, a cyclone at $50–100, a printed reader with lens and LEDs under $50, and a used smartphone. Running cost is under $1 per block.

The kit adds no communications infrastructure and reuses existing roles, namely the loading-site monitor, ticket and tower in FEMA-style operations, or the weighbridge clerk elsewhere. Adopters would be UN agencies, civil-protection bodies, debris-management contractors and NGOs.

The barriers are regulatory conservatism towards a non-reference method, which is mitigated by positioning it strictly as a screen that escalates controls, and the need for a lean training module of about one hour.

## Risk & Counterarguments
- **False negatives.** Short-fibre-dominated aerosols, upwind placement or low retention could miss asbestos. For this reason green never relaxes baseline controls and missing tokens default to red.
- **False positives.** Non-asbestos needles waste water and time, though several of these are themselves hazardous.
- **Risk compensation.** Crews may treat green as "safe".
- **Gaming.** Coupons could be swapped or samplers shielded. Numbered frames, ticket binding and blank audits reduce this.
- **Handling risk.** Loaded coupons must stay sealed.
- **Legal status.** A presumptive result has no standing as compliance evidence, so retained filters need accredited analysis.
- **Ethics.** Exposure ledgers create liability that contractors may resist, and identifying individual workers raises privacy issues.

## Open Questions & Future Research Directions
- What is the retained-visible fraction against fibre length, face velocity (0.1–0.5 m/s) and mesh type (25 µm steel against 10–20 µm nylon or electroformed nickel)?
- Does central blocking or a tilted-view read improve counts of dangling fibres?
- What is the realistic limit of detection in dust at 30 mg/m³ and above?
- Can polarisation or dual-wavelength scatter add mineral discrimination?
- Can the wire-scatter dust index be calibrated against gravimetric mass well enough to compute "dust per load" scores for contractor feedback?
- Could trucks carry passive coupons?
- Would a silica spot-test on the backup filter extend on-site confirmation?

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is the NIOSH screen work ([Ku et al. 2014](https://pubmed.ncbi.nlm.nih.gov/24417374/); [Ku & Deye 2019](https://www.tandfonline.com/doi/full/10.1080/02786826.2019.1652725)). It establishes length-selective fibre collection on mesh, but only as a laboratory classifier analysed downstream by conventional instruments. The closest field method is [fluorescence microscopy with asbestos-binding proteins](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12133516/). Mesh capture itself is not claimed as new. The new elements are:

1. Reading the open voids of a mesh as a zero-background dark-field detection field.
2. Pairing an aerodynamic thinness cut with a geometric length gate so that low-resolution optics suffice.
3. A fail-safe physical token loop that binds each result to a load ticket and returns it to the loading face.

## References & Prior Art Checks
- Ku, Deye, Turkevich (2014), screens removing long fibres: https://pubmed.ncbi.nlm.nih.gov/24417374/
- Ku & Deye (2019), fibre collection efficiency on nylon mesh: https://www.tandfonline.com/doi/full/10.1080/02786826.2019.1652725
- Fluorescence asbestos detection review (2025): https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12133516/
- Kahramanmaraş dust measurements: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12027378/
- FEMA 327 Debris Monitoring Guide: https://portal.ct.gov/demhs/-/media/demhs/_docs/leop/fema327debrismonitoringguidepdf.pdf?rev=789b97df571b45a386b724fa20ff4ad7&hash=56514F82070A3E74048CDC78E8D1977A
- OSHA 29 CFR 1910.1001: https://www.ecfr.gov/current/title-29/subtitle-B/chapter-XVII/part-1910/section-1910.1001
- From recall: NIOSH Methods 7400 and 0600; Switz et al. (2014), reversed-lens phone microscopy, PLoS ONE.

**Prior art searched:**
1. "Ku Deye Turkevich "screens" removing long fibers from an aerosol stream nylon mesh fiber length classification". Used the 2014 paper and the 2019 follow-up.
2. "field asbestos fiber screening smartphone dark-field microscope fibers captured on wire mesh screen openings airborne on-site detection". Used the fluorescence-microscopy review and OSHA 1910.1001. No matching device was found.
3. "debris removal truck load ticket air sample asbestos on-site rapid screening feedback to loading site earthquake rubble dust monitoring". Used FEMA 327 and the Kahramanmaraş study. No integrated ticket-feedback system was found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/mesh-void-fibre-screening-with-haul-cycle-token-signalling-for-disaster-rubble-clearance)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-mesh-void-fibre-screening-with-haul-cycle-token-signalling-for-disaster-rubble-clearance)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-mesh-void-fibre-screening-with-haul-cycle-token-signalling-for-disaster-rubble-clearance)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Mesh-Void-Fibre-Screening-with-Haul-Cycle-Token-Signalling-for-Disaster-Rubble-Clearance.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Implementation-Guide-Mesh-Void-Fibre-Screening-with-Haul-Cycle-Token-Signalling-for-Disaste.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Industry-Impact-Report-Mesh-Void-Fibre-Screening-with-Haul-Cycle-Token-Signalling-for-Disas.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/K0EGwbmTgOfFNFIaEiE6V90AciQ-xyZIOz0Z5o9_-Y8)
- [View Implementation Guide on Arweave](https://arweave.net/Ox9z431kREKON_a7wcjhkPQmma2onT5b2U1Ah8aAQdI)

**Suggested Citation:**
> Unpatentable.org (2026). *Mesh-Void Fibre Screening with Haul-Cycle Token Signalling for Disaster Rubble Clearance.* Defensive Publication Series.
> https://unpatentable.org/innovation/mesh-void-fibre-screening-with-haul-cycle-token-signalling-for-disaster-rubble-clearance

---

```json
{
  "domain": "Construction & Infrastructure",
  "subdomain": "Disaster-Zone Operations",
  "published": "2026-11-28",
  "arweave_main_tx": "K0EGwbmTgOfFNFIaEiE6V90AciQ-xyZIOz0Z5o9_-Y8",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "Ox9z431kREKON_a7wcjhkPQmma2onT5b2U1Ah8aAQdI",
  "value_unlocked": "$30B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
