# Project Overview

## Problem
A sensor signal of interest at 1 kHz is modeled alongside higher-frequency interference at 10 kHz. The assignment asks for passive RC two-port arrangements that meet gain bounds while considering finite source and load resistance.

## Alternatives
- **Design A:** one series-R / shunt-C section; the report uses 100 Ω and 470 nF as its comparison design.
- **Design B:** two cascaded series-R / shunt-C sections; the report's selected network uses 100 Ω and 150 nF in each section.

## Analysis flow
1. Define source resistance, nominal load, frequency targets, load cases, and preferred-value grids.
2. Form ABCD matrices for the RC sections and compute loaded source-to-output transfer gain.
3. Search candidate component combinations that meet nominal limits.
4. Test nominal plus all simultaneous ±5% corners across the specified load values.
5. Rank robust candidates using normalized margin to the two gain constraints.
6. Compare load variation and one-component-at-a-time tolerance sensitivity.
7. Independently validate the selected two-section network at 1 kHz using nodal equations.
8. Export CSV tables and generate magnitude/phase plots with the companion script.

## Technology
- MATLAB scripts (`.m`)
- CSV candidate data tables
- DOCX/PDF report supplied as source material (not included in this public-ready package because it contains student roll identifiers)

## Evidence/status
- **Implemented, verification pending:** scripts are present and internally documented; execution in MATLAB was not conducted during this packaging pass.
- **Unknown / needs confirmation:** individual contribution split between listed students; any physical circuit build or measurement activity.

## Visual evidence
Two screenshots supplied by the user are included in `media/` and embedded in the README:
- `nominal-load-design-comparison.webp` — nominal-load magnitude and phase response comparison.
- `selected-design-load-variation.webp` — selected design response across three load values.
These are screenshots of MATLAB figure windows, not raw exported plots.
