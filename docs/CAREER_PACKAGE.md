# Career Package

## GitHub metadata
- **Repository name:** `passive-two-port-rc-filter`
- **Short description:** MATLAB analysis of passive RC two-port low-pass filter designs, including loaded gain, candidate search, tolerance robustness, and nodal validation.
- **Topics:** `matlab`, `signal-processing`, `circuit-analysis`, `rc-filter`, `two-port-networks`, `abcd-matrix`, `engineering-coursework`

## LinkedIn Project entry
**Title:** Passive Two-Port RC Filter Design and MATLAB Analysis

**Description:** Co-developed an ECE2108 signal-processing project comparing single-section and two-section passive RC low-pass networks. MATLAB scripts model source and load resistance through ABCD matrices, search preferred component values against 1 kHz and 10 kHz gain constraints, investigate three load conditions, and screen simultaneous ±5% component tolerance corners. The selected two-section design is also checked with an independent nodal-equation calculation. Numerical findings are simulation-derived; physical bench verification is not documented in the supplied materials.

## LinkedIn announcement draft
I’m sharing an ECE2108 Signal and Systems project focused on the design and MATLAB analysis of passive two-port RC filters.

The project compares a single RC section with a two-section RC ladder, accounting for source and load resistance rather than treating the filter as an ideal unloaded network. The analysis includes preferred-value candidate search, load variation, ±5% tolerance-corner screening, and an independent nodal-equation validation at 1 kHz.

The selected model prioritizes preserving the useful 1 kHz signal while keeping the 10 kHz gain below the specified limit. A key takeaway was how adding a passive stage changes the trade-off between signal preservation, interference attenuation, component count, and robustness.

This is simulation work; I’m continuing to distinguish calculated results from physical measurements.

#MATLAB #SignalProcessing #CircuitDesign #ElectricalEngineering

## Resume bullet (shared-project cautious wording)
- Co-developed a MATLAB-based analysis of passive two-port RC low-pass filter alternatives using ABCD matrices, preferred-value component search, load variation, simultaneous ±5% tolerance-corner screening, and independent nodal-equation validation.

**Individual-contribution TODO:** confirm which parts you personally designed, coded, derived, or documented before converting this into a solo-ownership bullet or adding specific achievement claims.

## Supported skills
- MATLAB scripting and numerical analysis
- Linear circuit modeling
- Two-port network / ABCD matrix analysis
- RC filter design
- Load and component-tolerance analysis
- Nodal-equation validation
- Technical report writing

## Interview talking points
- Why the loaded transfer function includes both Rs and RL.
- ABCD matrices as a convenient way to model cascaded RC sections.
- Trade-off: Design A has fewer components and stronger 10 kHz rejection; Design B preserves more 1 kHz gain and has a better reported robust margin.
- Why testing simultaneous tolerance corners differs from one-component-at-a-time sensitivity.
- Model limitations and next step: run MATLAB reproducibly, capture generated plots, and if applicable compare against bench measurements.
