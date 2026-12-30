# OHM2ENG

![License](https://img.shields.io/badge/license-all%20rights%20reserved-b0413e)
![i18n](https://img.shields.io/badge/i18n-Hebrew%20%7C%20English-4a7fb5)
![Runs on](https://img.shields.io/badge/runs%20on-Cloudflare%20Workers-f38020)

> A browser-based electrical circuit simulator with a deep, interactive education layer.
> **Draw a circuit → press Run → get real results** - DC, AC / Bode, transient, sweeps, noise, pole-zero, Monte-Carlo and Fourier, from an engine held to ngspice - plus full engineering & computer-science courses built on real emulators, graded labs, and an optional USB card that answers the very same exercise from a real breadboard.

🌐 **Live:** [ohm2eng.com](https://ohm2eng.com)

*A public overview of OHM2ENG. The full project source is private - access is available on request (see [Status](#status)).*

![OHM2ENG - a diode rectifier circuit simulated live, with the oscilloscope showing input vs. rectified output](docs/screenshot.png)

<sub>*A half-wave rectifier running live - the oscilloscope shows the input sine (green, channel 2) against the rectified output (yellow, channel 1), and the 0.7 V the diode keeps for itself. Solved by the MNA engine, right in the browser.*</sub>

### The whole loop, end to end

![A guided lab: the task opens, a diode bridge with a filter capacitor and a load is built and wired, Run starts it, the oscilloscope shows both ends of the load and the smoothed DC voltage between them, and the lab grades the result](docs/demo-lab-bridge-v3.gif)

<sub>*One lab section from start to finish. The task asks for a DC supply from a grounded source; a function generator, a diode bridge, a filter capacitor and a load get wired up; **Run** solves the transient live, right in the browser, in a background worker; the oscilloscope shows the two ends of the floating load (yellow and green) and, on its Math trace, the DC voltage between them; and **Check** grades the circuit against the lab's own requirement - a ripple of at most 0.5 V - and compares it with the formula. Nothing here is mocked: the 0.26 V ripple around 3.43 V comes out of the solver.*</sub>

---

## Purpose

**OHM2ENG exists to be the single place a student needs, instead of a dozen scattered tools.**

The philosophy is *learn by doing, then get verified*. Every exercise ends in a grade produced by running the student's own work - solving their circuit, or executing their code - never by matching it against a stored answer.

A teaching platform first, and a serious circuit simulator second.

### What sets it apart

- **Graded by running the work, not by matching it.** The engine solves the student's own circuit and the emulators execute the student's own code; the checker reads the result. There is no answer string to copy.
- **A simulator that is checked against a reference, not only against itself.** The engine is compared with ngspice, the open-source SPICE, by golden-output tests and by fuzzers that feed random circuits to both.
- **The same exercise on a real breadboard.** One USB card replaces the lab bench (scope, generator, DC source, multimeter). The exercise, and the code that grades it, stay exactly the same, and the measured trace can be laid over the simulated one.
- **Everything in one browser tab.** Nothing to install. Simulator, two courses, three graded labs and interview prep, in Hebrew and English. A guest gets all of it.

---

## Who it is for

**Electrical-engineering and computer-science students** - from their first digital-circuits and computer-architecture courses, through the analog and digital lab courses, to the job interview at the end - and **the lecturers who teach them**, who can follow a class's progress from inside the app. With the OHM2ENG card it is also a **lab in a bag**: a student rehearsing an experiment before the lab session, or one who missed sessions - on reserve duty, for instance - can build the circuit on a breadboard, measure it and be graded, without a lab. The whole interface runs in **Hebrew and English**.

---

## What is this?

OHM2ENG does two big things in the browser, and a third that reaches outside it:

1. **Analog + digital circuit simulator.** Place components on an HTML5 canvas - 268 of them, from resistors, transistors and op-amps to sources, logic gates and ICs - wire them up, hit **Run**, and read results back through virtual instruments: a **function generator**, a **multimeter**, a **curve tracer**, and a 2- or 4-channel **oscilloscope** laid out like the one on a lab bench - with triggering, cursors, automatic measurements, Math, FFT, **Bode** (its Frequency Response screen) and **digital lines** decoded as a bus, all in the one window.

   Underneath is a SPICE-class engine: DC operating point, AC / Bode, transient, parameter sweeps, noise, transfer function, pole-zero, Monte-Carlo tolerance runs and Fourier / THD. Devices are modelled the way SPICE models them - Gummel-Poon BJTs; MOSFETs with a smooth subthreshold-to-saturation channel, a body diode and datasheet capacitances; junction capacitance on diodes, BJTs and JFETs - and parts such as the TL431, optocouplers, photodiodes and power MOSFETs take their numbers straight from the manufacturer's datasheet. **The engine is held to ngspice**, the open-source reference simulator: dozens of tests compare it against golden ngspice output, and differential fuzzers throw random circuits at both simulators and compare the answers.

![A guided RC low-pass filter lab, graded correct, with the oscilloscope's Frequency Response screen showing gain and phase](docs/screenshot-lab-bode.png)

<sub>*A guided lab: design an RC low-pass filter with a 159 Hz corner, then sweep it on the oscilloscope's Frequency Response screen - gain and phase, with the -3 dB marker on 158.8 Hz. The task states the requirement, not the values; the check measures the corner and the slope of the student's own circuit.*</sub>

2. **An electrical-engineering & CS learning platform.** A 16-lecture digital-circuits course; a comprehensive **computer-architecture course** whose *first part* is building a working computer from a single NAND logic gate up (through **Hack**, a **VM**, and a **Jack compiler**), and which then goes well beyond that foundation into **RISC-V, datapath & control, pipelining, caches, and virtual memory** - with genuine emulators at every layer.

   Chip levels are *drawn*; from project 4 on they are *written* - the student types real **Hack assembly** and later **RISC-V**, and the emulator runs the program to decide whether it passed.

   Alongside it: **graded labs** - 28 experiments with 185 sections in three labs, each section checked against the student's own work by solving their circuit, reading its waveforms or running its truth table - and **job-interview prep** (a career center of graded EE/CS questions). All of it is wrapped in a Leitner **spaced-repetition** scheduler and cloud progress sync. **Guests** get every course, instrument and interview; **registered** users also save circuits and sync progress across devices. **Lecturers** get a class view: students join their class with a code, and the lecturer follows their progress and study time.

![Building an XOR gate from NOT, AND, and OR gates in the computer-architecture course, with the live HDL preview showing the chip the drawing describes](docs/screenshot-logic.png)

<sub>*The computer-architecture course in action: build an XOR gate from NOT / AND / OR primitives, watch the live HDL preview write the `CHIP Xor` definition as you wire it, then have it graded against its full truth table - one step on the path from a single logic gate up to a working CPU.*</sub>

![An interview question in the career center: an op-amp integrator, answered blind, with the oscilloscope revealed afterwards showing the triangle wave the answer predicted](docs/screenshot-career.png)

<sub>*Interview prep, graded. An op-amp integrator fed a square wave: the question asks for the time constant, then for the peak-to-peak swing of the output - and the oscilloscope stays **hidden** while you answer, so the numbers have to be derived rather than read off. Answer both correctly and the scope opens on the triangle wave you just predicted - 1 V peak to peak - followed by the interviewer's next question.*</sub>

---

## The core idea: one circuit, swappable result producers

The browser owns the circuit - it draws it, edits it, and turns it into a netlist. Where the *numbers* come from is a separate, swappable layer, and the exercise's grader never knows which one answered:

1. **In the browser - the default.** The solver, a **Modified Nodal Analysis (MNA)** engine with a sparse LU, **Newton-Raphson** iteration and full device models, is one module that also ships to the client. Any circuit of up to 30 nodes is solved right in the page - the transient in a background worker, so the UI stays responsive and *Stop* really stops. No network round-trip per Run.
2. **On the server - large circuits.** Above that, the very same engine runs in a Cloudflare Worker, where a heavy solve does not block the tab, under a bounded work budget.
3. **On a real breadboard - optional.** With the OHM2ENG card attached, real measurements fill the exact context the solver would have filled (see below).

Purely digital circuits skip the analog solver altogether and evaluate as boolean logic in the browser.

**→ For a deeper look at the design, read [ARCHITECTURE.md](ARCHITECTURE.md).**

---

## Optional: solve the same exercise on real hardware

Every exercise is fully solvable in simulation, and always will be. But a student who wants to can **build the circuit on a breadboard**, plug the **OHM2ENG card** (below) into the computer, and answer the *same* task with *real* measurements.

The point is that nothing about the exercise changes. The grader does not know which arena it is in: a real measurement is fed into the exact context the checker already consumes, so the same question, checked the same way, is now answered by a physical circuit. There is also a **compare** view that plots the simulated and measured waveforms on one shared axis and names the difference - gain, offset, or genuine shape - which is where the interesting learning actually happens.

Design rules worth stating: the bridge **informs, it never locks** (no exercise becomes unsolvable without a board); the instrument is treated as **untrusted input** and validated at one boundary; trusting a measurement requires a **three-step calibration** proved against a reference on the card itself, not against the student's own wiring; and the whole feature stays **hidden from students who have never connected a board**, so nobody meets it before it means anything to them.

### The card

<p align="center">
  <img src="docs/hil-card-3d.jpg" width="60%" alt="3D render of the assembled OHM2ENG card: the controller module and USB-C port at the top left, two power converters at the top right, and the 20-pin breadboard connector on the bottom edge">
  <img src="docs/hil-card-top-layer.jpg" width="37%" alt="The top copper layer of the OHM2ENG card: copper with its ground pour in red, silkscreen in yellow">
</p>

<sub>*The OHM2ENG card as designed - the assembled board and its top copper layer, rendered from the design files.*</sub>

<p align="center">
  <img src="docs/bench-divider-sim-vs-hw.jpg" width="32%" alt="A frequency divider on a breadboard: the simulated scope and the measured one side by side on the laptop, the card wired below">
  <img src="docs/bench-differentiator-sine-cosine.jpg" width="32%" alt="An op-amp differentiator on a breadboard: sine in, cosine out - the simulated scope and the measured one side by side on the laptop">
  <img src="docs/bench-diode-iv-xy.jpg" width="32%" alt="A diode's current-voltage curve on the hardware scope in X-Y mode, the card and breadboard in front of the laptop">
</p>

<sub>*The real card on the bench, November 2026. Left: a flip-flop frequency divider - the simulated scope and the measured one side by side, on the same circuit. Middle: an op-amp differentiator - a sine goes in and a cosine comes out, simulated and measured on the same screen. Right: a diode's I-V curve drawn by the hardware scope in X-Y mode.*</sub>

<p align="center">
  <img src="docs/demo-hw-astable-pot-hand.gif" width="70%" alt="The bench, live: on the laptop the hardware scope shows two monostables at rest as flat lines until one pulse from the card's generator starts them oscillating; then a hand turns a potentiometer on the breadboard with a screwdriver, and the waveform on the screen changes as it turns">
</p>

<sub>*Live, not a capture: two monostables wired in a loop sit at rest until one pulse from the card's generator starts them, and the loop keeps oscillating after the generator stops. Then the potentiometer on the breadboard is turned with a screwdriver, and the duty cycle and frequency change on screen as it turns (the start at 2x speed, the turning at 3x).*</sub>

One USB card in place of a lab bench. It **measures** the student's breadboard and **feeds** it:

- a **4-channel oscilloscope and voltmeter** - ±33 V, auto-ranging down to 4 mV steps
- a **function generator** - sine, triangle or square, up to 100 kHz
- a **programmable DC supply** - current-limited, so a short is harmless
- a **current meter**, plus **resistance** and **capacitance** readings
- **5 digital lines**, each an input or an output

All of it over the one cable that also powers the card - no bench supply, no driver to install. The student builds on a breadboard, runs jumper wires from a single labelled connector, flips the task from *Simulation* to *Hardware*, and the app works out from the drawn circuit which output drives what. The outputs stay disconnected until the card is ready, so nothing reaches the breadboard by accident.

On screen it behaves like a bench instrument: a scope with per-channel scales, a trigger, automatic measurements computed by the very functions that grade the exercises, saved reference traces, an X-Y mode, a Bode sweep, and digital lines read as a bus, which say whether a counter actually counts; and a multimeter that prints every reading with its uncertainty.

> **Status:** built, calibrated and **in use since November 2026** - filters, Bode sweeps, frequency dividers, counters, a diode's I-V curve and component readings have been measured on it. Cards are assembled in small numbers; until ordering opens on the site, ask through the feedback button in the app.

---

## Tech stack

| Layer | Technology |
|-------|-----------|
| **Client** | Vanilla ES6 modules + HTML5 Canvas (no framework) |
| **Server** | Cloudflare Worker - Hono framework, TypeScript |
| **Solver** | MNA with a sparse LU + Newton-Raphson, variable-step transient (~23,600 lines, isomorphic client/server), held to ngspice |
| **Hardware** | Web Serial → the OHM2ENG USB card, its own firmware |
| **Hosting** | Cloudflare Pages + Worker |
| **i18n** | Hebrew / English |

---

## Highlights

- **268 components** across **32 categories** in the parts library, many with numbers read from the manufacturer's datasheet
- **Nine analyses:** DC operating point, AC / Bode, transient, parameter sweeps, noise, transfer function, pole-zero, Monte-Carlo tolerance and Fourier / THD
- **Held to ngspice** - golden-output tests for SPICE export, noise, transfer function, pole-zero and Fourier, plus differential fuzzers that run random circuits through both simulators
- Real device physics: Gummel-Poon BJTs, MOSFETs (smooth subthreshold channel, body diode, datasheet capacitances), diodes and JFETs with junction capacitance, thyristors, op-amps (soft saturation + oscillator modes)
- **An oscilloscope like the one on the bench** - 2 or 4 channels, Edge / Pulse trigger, Zoom, cursors, automatic measurements, Math, reference traces, X-Y, FFT, Frequency Response (Bode) and digital lines with a bus; the same panel for the simulation and for the real card. Beside it a multimeter, a function generator and a curve tracer
- **Continuous RUN, like a bench scope** (the default; a one-shot capture is one click away) - the circuit runs in real time, and a value edited mid-run changes the waveform without a restart
- **EDA-style wiring** - orthogonal auto-routing around parts, a junction dot only where three or more connections meet, real T-joins, and a wire selected as one object: what looks connected is connected
- **Graded labs** - 28 experiments, 185 sections, each checked against the student's own circuit
- **Comprehensive computer-architecture course** - 126 levels in 13 projects; its first part builds a computer from a single NAND gate up (Hack / VM / Jack), then it extends well beyond into RISC-V, datapath & control, pipelining, caches, and virtual memory; student code is actually executed and graded, not pattern-matched
- **Job-interview prep** - a career center of graded EE/CS questions
- **Optional hardware bridge + the OHM2ENG card** - one USB card that is a 4-channel scope, generator, DC supply and multimeter, its scope with Bode and digital lines: build the circuit for real and answer the same graded exercise with real measurements; a compare view puts the simulated and measured waveforms on one axis
- **Class view for lecturers** - students join with a code; the lecturer follows progress and study time
- **10,000+ automated tests** - unit, Worker route, and browser end-to-end
- SPICE netlist import / export
- Electrical Rule Check (ERC)
- Spaced-repetition mastery tracking + two-way cloud progress sync

---

## Try it

It's **live and free to start** - open **[ohm2eng.com](https://ohm2eng.com)** in any browser, with nothing to install. Jump straight in as a guest - every course, lab and instrument is open - or create an account to save your circuits and progress in the cloud, on any device. Works on desktop and tablet, in English or Hebrew.

---

## Status

> **This repository is only a condensed overview - a summary of what OHM2ENG is.**
> The **complete project**, documented in far greater detail, lives in a separate **private repository**: the full source code (client, Cloudflare Worker solver, all course content and emulators), two in-depth books (the architecture, and the project's story, decisions and illustrated user guide), the CI pipeline, and the full test suites - everything. Access to the full private repository can be granted on request - feel free to reach out (for example, via LinkedIn).

The application is live at **[ohm2eng.com](https://ohm2eng.com)** - no setup required. This is a proprietary project - see [LICENSE](LICENSE).

© OHM2ENG. Built with vanilla ES6, HTML5 Canvas, and Cloudflare Workers.
