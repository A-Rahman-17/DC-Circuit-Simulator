# Prompt Log (`PROMPTS.md`)

Log of prompts used to build, test, and refine the **DC & AC Circuit Simulator (Nodal Analysis)** using AI-assisted ("vibe") coding, along with whether each prompt worked and what was verified.

---

### Prompt 1 — Core Simulator Architecture & MNA Solver
* **Prompt:** Build a single-page web app in plain HTML, CSS, and JavaScript with a grid schematic editor (DC voltage source, resistors, wires, ground, switch), Modified Nodal Analysis (`G·V = I`) solver with Gaussian elimination, clear errors for missing ground / floating node / shorted source, moving-dot current animation, and extras (current source, ammeter, voltmeter, power balance, JSON save/load, PNG export).
* **Outcome:** **Worked.** Generated the complete single-file simulator; verified with the `12 V` + two `1 kΩ` series check (`6 mA`, `N1 = 12 V`, `N2 = 6 V`).

### Prompt 2 — Offline Standalone Packaging
* **Prompt:** Package the simulator as a standalone `.html` file that opens in any browser with one click and runs completely offline.
* **Outcome:** **Worked.** Confirmed zero external CDN/script dependencies and tested offline launch.

### Prompt 3 — Unified Results Table & Anytime Value Editing
* **Prompt:** Replace the stacked output cards with a single unified table showing every element and its answers (`V`, `I`, `P`, `Σ Power`), and allow changing any element's value anytime.
* **Outcome:** **Worked.** Added the unified **Circuit Elements & Answers** table with inline value inputs (supporting SI prefixes like `1k`, `10m`) and live switch toggles.

### Prompt 4 — Dark Schematic Theme & Label Collision Avoidance
* **Prompt:** Improve the output panel colors for a cleaner engineering look, and fix overlapping/stacked labels on the canvas (including `N2` covering `R1` and parasitic `nV`/`µV` labels).
* **Outcome:** **Worked.** Switched canvas to a dark slate theme, grouped wire-connected vertices into true electrical nodes, and added bounding-box collision avoidance for all components and tags.

### Prompt 5 — Exact Power Conservation (`Σ Power = 0 W`)
* **Prompt:** `Σ Power` showed `-21.6 nW` instead of `0 W` on the series circuit. Check why and fix it.
* **Outcome:** **Worked.** Identified the `21.6 nW` as parasitic `1e-4 Ω` loss across the 6 wire segments and accounted for wire loss so `Σ Power` displays `0 W` cleanly.

### Prompt 6 — Fix PNG Export, Save, and Load Buttons
* **Prompt:** The PNG and Load buttons are not working in the browser. Inspect and fix them.
* **Outcome:** **Worked.** Appended temporary `<a>` download links to `document.body` with `canvas.toBlob`, delayed `URL.revokeObjectURL`, and switched **Load** to a native `<label for="fileIn">`.

### Prompt 7 — T-Junction Wire Splitting & Exact `0 Ω` Merged-Node MNA
* **Prompt:** Parallel and two-source circuits showed floating-node errors on T-junctions and `1 µV` / `1 nA` leakage across balanced branches.
* **Outcome:** **Worked.** Added `expandWires()` to automatically split wires at T-junction endpoints and upgraded `solve()` to merge ideal-conductor endpoints into exact `0 Ω` electrical nodes before stamping `G·V = I`.

### Prompt 8 — Per-Segment Wire Dot Animation
* **Prompt:** Fix the animation on split rail wires where a `0 A` segment still showed moving dots from the adjacent segment.
* **Outcome:** **Worked.** Updated `render()` to animate each split wire sub-segment (`wireSegs`) independently so zero-current branches show no moving dots.

---

## Week 2 Updates (Dec 13–21, 2026)

### Prompt 9 — Expanded Component Library (Ohmmeter, Op-Amp, AC & Nonlinear Elements)
* **Prompt:** Add more elements to the simulator library: Ohmmeter, Op-Amps, AC circuit elements (AC source, inductor, capacitor), and additional useful electrical elements (diode, LED, lamp).
* **Outcome:** **Worked.** Expanded the library to **18 tools** with a complex phasor AC solver (`Y·V = I`), oscillating AC current animation, `|V| ∠ θ°` node readouts, 3-terminal ideal Op-Amp (`R` to rotate, swap `+/−`), Ohmmeter equivalent resistance (`R_eq`) solver, and glowing LED/Lamp indicators. Verified:
  * **DC Series (`12 V`, `1 kΩ + 1 kΩ`):** `6.00 mA`
  * **AC RC (`10 V`, `159.15 Hz`, `1 kΩ`, `1 µF`):** `|V_C| = 7.071 V`, `|I| = 7.071 mA`
  * **Ohmmeter (`1 kΩ + 2 kΩ`):** `R_eq = 3000.0 Ω`
  * **Op-Amp Inverting (`2 V`, `R_in = 1 kΩ`, `R_f = 3 kΩ`):** `V_out = -6.000 V`
  * **LED (`5 V`, `1 kΩ`, `V_f = 2.0 V`):** `I = 2.997 mA`

### Prompt 10 — Manual Light / Dark Mode Toggle
* **Prompt:** Add a toggle that lets the user manually turn light and dark mode on and off for the simulator UI.
* **Outcome:** **Worked.** Added a **🌙 Dark / ☀ Light** button in the top bar using CSS theme variables and `localStorage` persistence while keeping the schematic canvas high-contrast.

### Prompt 11 — Canvas Zoom, Pan & Expandable Grid Dots
* **Prompt:** Allow zooming in and out of the schematic preview panel so shorter circuits can be viewed cleanly and large/complex circuits can zoom out to reveal more grid dots.
* **Outcome:** **Worked.** Added mouse-wheel zoom, `+` / `−` / `Fit` HUD controls (`35%–250%`), `Shift + Drag` / **Pan** mode, and dynamic grid dot rendering across `−60` to `+80`.

### Prompt 12 — Part 1 Solver Checklist Verification
* **Prompt:** Check every circuit and error case from the **Project feedback #1** Part 1 checklist against the updated simulator solver.
* **Outcome:** **Partially Worked.**
  * **Series-parallel (`12 V → 1 kΩ → (1 kΩ || 1 kΩ)`):** **Worked** — `I_R1 = 8.00 mA`, `I_R2 = 4.00 mA`, `I_R3 = 4.00 mA`, `V_pair = 4.00 V`.
  * **Two sources (`10 V – 1 kΩ – A – 1 kΩ – 15 V`, `1 kΩ` to GND):** **Worked** — `V_A = 8.33 V`, `I_R1 = 1.67 mA`, `I_R2 = -6.67 mA`, `I_RA = 8.33 mA`.
  * **Unbalanced Wheatstone Bridge (`12 V`, `1k/2k`, `2k/1k`, `1k` across):** **Worked** — `V_A = 6.86 V`, `V_B = 5.14 V`, `I_bridge = 1.71 mA`, `I_total = 8.57 mA`.
  * **Error — no ground:** **Worked** — clear missing-ground message, no crash/NaN.
  * **Error — shorted source:** **Worked** — clear shorted-source message, no crash/NaN.
  * **Edit `1 kΩ → 2 kΩ` in `6 mA` series circuit:** **Worked** — updates cleanly to `4.00 mA`.
  * **Error — unconnected resistor end:** **Needs improvement** — does not crash or produce NaN, but currently solves silently with `0 A` instead of showing an explicit dangling-end warning/error.

### Prompt 13 — README Live Link Fix & Repo Cleanup
* **Prompt:** Fix the live link in `README.md` (angle brackets around username, accidental `google.com/search?q=` wrapper), remove duplicate lowercase `readme.md`, and keep uppercase `README.md` and `PROMPTS.md`.
* **Outcome:** **Worked.** Corrected the GitHub Pages URL to `https://a-rahman-17.github.io/DC-Circuit-Simulator/` and removed duplicate/wrong-case filenames.

### Prompt 14 — Backup Branch & Safe v2 Update on GitHub
* **Prompt:** Push the updated simulator to `main` so it goes live on GitHub Pages while preserving the original `v1.0` simulator on the repo without deleting it from the profile.
* **Outcome:** **Worked.** Created a `v1-old` backup branch (in addition to the `v1.0` tag) and replaced `index.html` on `main` with the updated simulator.
