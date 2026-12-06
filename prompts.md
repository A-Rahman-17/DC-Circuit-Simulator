# Prompt Log (`PROMPTS.md`)

Log of prompts used to build, test, and refine the **DC Circuit Simulator (Nodal Analysis)** using AI-assisted ("vibe") coding.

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

### Prompt 7 — T-Junction Wire Splitting & Exact $0\ \Omega$ Merged-Node MNA
* **Prompt:** Parallel and two-source circuits showed floating-node errors on T-junctions and `1 µV` / `1 nA` leakage across balanced branches.
* **Outcome:** **Worked.** Added `expandWires()` to automatically split wires at T-junction endpoints and upgraded `solve()` to merge ideal-conductor endpoints into exact $0\ \Omega$ electrical nodes before stamping `G·V = I`.

### Prompt 8 — Per-Segment Wire Dot Animation
* **Prompt:** Fix the animation on split rail wires where a `0 A` segment still showed moving dots from the adjacent segment.
* **Outcome:** **Worked.** Updated `render()` to animate each split wire sub-segment (`wireSegs`) independently so zero-current branches show no moving dots.
