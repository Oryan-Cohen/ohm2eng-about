# OHM2ENG

> **Draw a circuit, press Run, get graded. Then build the same circuit on a real breadboard, and let the same checker grade the real measurement.**

A circuit simulator, engineering courses and graded labs in one browser tab, with an optional USB card that takes the place of a lab bench. In Hebrew and English.

🌐 **[ohm2eng.com](https://ohm2eng.com)** - free to start, nothing to install, no account needed.

<p align="center">
  <img src="docs/screenshot.png" width="67%" alt="A diode rectifier simulated live in the browser, with the oscilloscope showing its input and output">
  <img src="docs/bench-card-diode.jpg" width="30%" alt="The OHM2ENG card wired to a breadboard with a diode and a resistor">
</p>

<sub>*Left: a diode and a resistor in the simulator. Right: a diode and a resistor on a real breadboard, wired to the OHM2ENG card - it measured 0.659 V on the diode, and the same check that grades the simulation answered Correct.*</sub>

## See it work

![A lab task is read, a diode bridge with a capacitor and a load is built, Run starts it, the oscilloscope shows the input sine and the smoothed output, and the lab answers Correct](docs/demo-lab-bridge.gif)

<sub>*A lab task from start to finish: turn a 5 V sine into DC with a ripple of at most 0.5 V. **Blue** is the input, on the generator. **Purple** is the rectified output - the voltage across the load. Neither end of the load is on ground, so the task measures both ends and the scope subtracts them (`A-B`). The output reads 3.42 V with a ripple of 0.26 V, and **Check** grades the student's own circuit by the same measurement.*</sub>

## What is in it

### 1. A circuit simulator

268 components, from resistors and op-amps to logic gates and ICs, and nine analyses, from DC and transient to Bode, noise and Monte-Carlo. Results are read the way they are in a lab: on a 2- or 4-channel oscilloscope with triggering, cursors, measurements, FFT, Bode and digital lines, next to a multimeter, a function generator and a curve tracer. The circuit runs continuously, and a value changed mid-run changes the waveform.

![A guided low-pass filter lab, graded correct, with the oscilloscope showing gain and phase against frequency](docs/screenshot-lab-bode.png)

<sub>*Designing a low-pass filter with a 159 Hz corner. The task gives the requirement and not the values; the check measures the corner of the student's own circuit.*</sub>

### 2. Courses, labs and interview prep

- **Computer architecture** - 126 levels, from a single NAND gate to a working computer, and on to RISC-V, pipelining, caches and virtual memory. The student's code really runs.
- **Digital circuits** - a 16-lecture course.
- **Graded labs** - 28 experiments in 185 sections.
- **Interview prep** - graded questions for electronics and computer-science jobs.
- **For lecturers** - a class view: students join with a code, and the lecturer follows their progress.

Every exercise is graded by running the student's own work, never by comparing it with a stored answer.

![Building an XOR gate in the computer-architecture course, with the hardware description written live beside the drawing](docs/screenshot-logic.png)

<sub>*Building an XOR gate, one step on the way from a single gate to a working CPU. The code on the side is written as the student draws.*</sub>

### 3. The OHM2ENG card: the same exercise, for real

One USB card that measures the breadboard and feeds it: a 4-channel oscilloscope, a function generator, a DC supply, a multimeter and five digital lines, all powered by the USB cable. The student flips the task from *Simulation* to *Hardware*, builds the circuit and presses Check. The question and the grading stay the same; only the numbers now come from a real circuit, and the two waveforms can be laid one over the other.

<p align="center">
  <img src="docs/hil-card-3d.jpg" width="55%" alt="A 3D render of the OHM2ENG card">
</p>

<p align="center">
  <img src="docs/bench-divider-new-scope.jpg" width="32%" alt="A frequency divider on a breadboard, with the simulator's scope and the card's scope side by side on the laptop (screen replaced after the photo)">
  <img src="docs/bench-differentiator-new-scope.jpg" width="32%" alt="An op-amp differentiator on a breadboard, sine in and cosine out, with both scopes on the laptop (screen replaced after the photo)">
  <img src="docs/bench-diode-new-scope.jpg" width="32%" alt="A diode's current-voltage curve on the card's scope in X-Y mode (screen replaced after the photo)">
</p>

<sub>*Top: the card, rendered from its design files. Below, the card on the bench: a frequency divider, an op-amp differentiator that turns a sine into a cosine, and a diode's current-voltage curve. The bench is as photographed; **the pictures on the laptop's screen were replaced afterwards** to show the scope as it looks today, so they are illustrations and not measurements.*</sub>

**Status:** built, calibrated and in use since November 2026. Cards are assembled in small numbers; ask through the messages button in the app. No exercise needs one: everything can be solved in simulation.

## Why trust the numbers

- **Checked against a reference.** The engine is compared with **ngspice**, the open-source reference simulator, on fixed test circuits and on random ones.
- **Parts from datasheets.** Many components take their values from the manufacturer's own sheet.
- **More than 10,000 automated tests**, of the engine, the server and the app in a real browser.

## Who it is for

Electrical-engineering and computer-science students, from the first digital course to the job interview, and the lecturers who teach them. With the card it is also a lab in a bag, for a student who wants to rehearse an experiment or who missed one, on reserve duty for instance.

## Under the hood

Plain JavaScript and HTML5 Canvas in the browser, with a circuit solver written for the project. The same solver runs in the page for small circuits and on Cloudflare Workers for large ones. **The design and the decisions behind it: [ARCHITECTURE.md](ARCHITECTURE.md).**

## About this repository

This is a public overview. The full source, the course content, the tests and two books of documentation are in a private repository; access can be given on request, for example through LinkedIn. All rights reserved, see [LICENSE](LICENSE).

© OHM2ENG
