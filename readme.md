# DC Circuit Simulator — Nodal Analysis (`G·V = I`)

A single-file, offline-ready browser DC Circuit Simulator built with plain HTML, CSS, and JavaScript using **Modified Nodal Analysis (MNA)** and Gaussian elimination with partial pivoting.

## Live Demo

* **GitHub Pages:** `https://<A-Rahman-17>.github.io/dc-circuit-simulator/`

## Features

* **Schematic Editor:** Snap-to-grid placement for DC voltage sources, current sources, resistors, wires (with automatic T-junction connection), switches, ground, ammeters, and voltmeters; rotate/flip (`R`), delete (`Del`), undo/redo (`Ctrl+Z` / `Ctrl+Shift+Z`), and JSON Save/Load.

* **MNA Solver (`G·V = I`):** Computes every node voltage, branch current, and element power (`Σ Power = 0 W`), with clear diagnostics for **missing ground**, **floating nodes**, and **shorted/conflicting sources**.

* **Live Animation & Table:** Moving current dots scaled to current magnitude and direction, non-overlapping live voltage/current tags, live switch toggling while running, and inline value editing anytime.

* **Extras:** Current source, Ammeter & Voltmeter, Power Balance table, and PNG schematic export.