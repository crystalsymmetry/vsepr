# The VSEPR Explorer

**Live app:** https://crystalsymmetry.github.io/vsepr/

An interactive 3D teaching app for the valence shell electron pair repulsion (VSEPR) model, made for first-year chemistry students and their teachers: from the electron-pair polyhedron to the molecular shape – which arrangement has the smallest repulsion, which symmetry is left, and how well does it agree with measured structures?

## Features

- **Gallery** of 34 molecules and ions, ordered by the number of electron pairs (2–9) and by type AX<sub>m</sub>E<sub>n</sub>; types without known examples can be explored too
- **Electron geometry vs. molecule**, with lone pairs drawn as lobes
- **Possible molecular shapes**: all distinct placements of the lone pairs on the polyhedron, ranked by Gillespie's counting rule
- **Repulsion balance**: LP–LP, LP–BP and BP–BP contacts by angle, shown as curved double arrows in 3D
- **Ideal vs. measured** angles, with notes on where and why molecules deviate
- **Symmetry**: point groups, symmetry descent with index, and all symmetry elements – shown and played as animated operations
- **Quiz**: a formula is shown, the gallery and all hints are hidden – name the electron geometry and the molecular shape, then see the 3D model with a short derivation
- **Expert mode**: a simple repulsion model on the sphere, model sums, 10–12 electron pairs and coordination polyhedra that are not VSEPR cases
- English and German interface, light and dark theme

## Data

Measured angles are common gas-phase or textbook values, largely after R. J. Gillespie & I. Hargittai, *The VSEPR Model of Molecular Geometry* (1991); only the angles are used, bond lengths are schematic. Individual references are being added. Point groups, symmetry elements, lone-pair arrangements and contact counts are computed by the app itself. More details and references: [About](https://crystalsymmetry.github.io/vsepr/about.html).

The app is a single HTML file without any external requests: [three.js](https://threejs.org/) r128 (MIT licence, `vendor/`) and the IBM Plex fonts (SIL Open Font License, `fonts/`) are served from this repository. No cookies, no tracking – see [Legal notice & privacy](https://crystalsymmetry.github.io/vsepr/legal.html).

This is a prototype. Corrections and suggestions are very welcome – please open an issue.

Developed by Frank Hoffmann (University of Hamburg), together with Claude (Anthropic).
