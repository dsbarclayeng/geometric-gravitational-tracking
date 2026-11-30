# geometric-gravitational-tracking
Closed-form volumetric spatial contraction model and 3-body Python simulation (D. Scott Barclay)

A Geometric Framework for Multi-Body Gravitational Tracking via Localized Spatial Contraction: A Discussion Paper

Author: D. Scott Barclay, B.Sc., M.Sc.
Version: Manuscript Version 12 (November 2026)
Permanent Zenodo Archive & DOI: https://doi.org/10.5281/zenodo.24507781

Overview

This repository contains the discussion paper and standalone Python simulation script modeling classical gravitational attraction as a localized, first-order volumetric spatial contraction (dVol/dt = -km) anchored to a stationary barycentric frame.

Repository Contents

• Barclay_Geometric_Tracking_v12.pdf — Complete discussion paper presenting the volumetric spatial contraction hypothesis, analytical derivations, 96-day planetary-scale three-body tracking matrix (Table 1), barycentric coordinate layout (Appendix A), and minimum spatial displacement protocol (Appendix B).
• tracking_model.py — Standalone Python 3 script (requires numpy and matplotlib) that computes all numerical entries in Table 1 and generates Figures 1, 1b, 2, 3, and 4 directly from the closed-form equations.

How to Run the Code

Execute python tracking_model.py in any standard Python 3 environment with numpy and matplotlib installed (or run directly in Google Colab) to output the 96-day Table 1 matrix and display the five geometric figures.
