# DC & AC Circuit Simulator — Nodal Analysis (`G·V = I`)

A single-file, offline-ready browser Circuit Simulator built with plain HTML, CSS, and JavaScript using **Modified Nodal Analysis (MNA)** and Gaussian elimination with partial pivoting.

## Live Demo

* **GitHub Pages:** [https://a-rahman-17.github.io/DC-Circuit-Simulator/](https://www.google.com/search?q=https%3A%2F%2Fa-rahman-17.github.io%2FDC-Circuit-Simulator%2F)

## Features

* **Schematic Editor:** Snap-to-grid placement with zoom & pan (`35%–250%`, expandable grid dots), manual **Light / Dark mode** toggle, rotate/flip (`R`), delete (`Del`), undo/redo (`Ctrl+Z` / `Ctrl+Shift+Z`), and JSON Save/Load.

* **Component Library (`18` tools):** DC voltage source, AC voltage source (RMS & frequency), current source, resistor, capacitor, inductor, ideal op-amp, diode, LED, lamp, switch, ground, ammeter, voltmeter, and ohmmeter (`R_eq`).

* **MNA Solver (`G·V = I` / `Y·V = I`):** Computes every node voltage (DC or AC phasor `|V| ∠ θ°`), branch current, and element power (`Σ Power = 0 W`), with clear diagnostics for **missing ground**, **floating nodes**, and **shorted/conflicting sources**.

* **Live Animation & Table:** Moving current dots scaled to current magnitude and direction (oscillating in AC mode), non-overlapping live voltage/current tags, live switch toggling while running, inline value editing anytime, and PNG schematic export.