---
title: "PCB Reverse Engineering: Hunting a Hardware Trojan in Gerber Files"
date: 2026-11-26
draft: false
translationKey: "pcb-hardware-trojan-gerber"
description: "A step-by-step guide to reading Gerber manufacturing files (.gbr), isolating a PCB's layers in gerbv, and spotting sabotage hidden in the copper of an open-source flight controller."
tags: ["cybersecurity", "hardware", "reverse-engineering", "pcb", "gerber", "hack-the-box"]
---

# 🛩️ PCB Reverse Engineering: Sabotage Hidden in the Copper

> **Level:** Beginner in hardware reverse engineering
> **Format:** Gerber manufacturing files (.gbr)
> **Goal:** Analyze a printed circuit board layer by layer to spot a malicious modification (hardware trojan) hidden in the copper

---

## 📋 Table of Contents

- [🛩️ PCB Reverse Engineering: Sabotage Hidden in the Copper](#️-pcb-reverse-engineering-sabotage-hidden-in-the-copper)
  - [📋 Table of Contents](#-table-of-contents)
  - [🎯 The Context](#-the-context)
  - [🧱 What a PCB and a Gerber File Are](#-what-a-pcb-and-a-gerber-file-are)
  - [🧰 Tool: gerbv](#-tool-gerbv)
  - [🔍 Listing the Provided Files](#-listing-the-provided-files)
  - [🕵️ Method: Isolating Layers One by One](#️-method-isolating-layers-one-by-one)
  - [🚩 Step 1 — An Anomaly in the Bottom Copper](#-step-1--an-anomaly-in-the-bottom-copper)
  - [🧩 Step 2 — Text Cut Off by a Drill Hole](#-step-2--text-cut-off-by-a-drill-hole)
  - [🔦 Step 3 — The Fragment Hidden in an Inner Layer](#-step-3--the-fragment-hidden-in-an-inner-layer)
  - [🏁 Assembling the Fragments](#-assembling-the-fragments)
  - [🗺️ Visual Recap](#️-visual-recap)
  - [🚀 Going Further](#-going-further)

---

## 🎯 The Context

The challenge's scenario: a team used a modified **open-source** flight controller to save time, and homemade drones keep crashing out of the sky. The design was **sabotaged before production**. The mission: examine the PCB's manufacturing files to identify suspicious modifications — a **hardware trojan** injected into the Gerber files before they were sent to the factory.

Unlike the previous two challenges (a software buffer overflow and a backdoor inside a VHDL circuit), here we're not reading executable code or a digital circuit's logical description: we're inspecting the **physical manufacturing blueprint** of a real electronic board.

---

## 🧱 What a PCB and a Gerber File Are

A **PCB** (Printed Circuit Board) is the board on which an electronic device's components are soldered. It serves two purposes:

- a **physical support** for components (chips, connectors, resistors...)
- **wiring**: instead of regular wires, **copper traces** etched directly into the board connect components to each other.

To save space, a board often stacks **several layers of copper**, separated by insulation. Here, the `HadesMicro` board has four: `F_Cu` (front), `In1_Cu` and `In2_Cu` (inner layers, invisible once the board is assembled), and `B_Cu` (back).

A **Gerber** file (`.gbr`) describes a single manufacturing layer (a copper layer, the soldermask, the silkscreen...) as textual instructions: "draw a line of such thickness from point A to point B", "drill a hole here", and so on. The full set of Gerber files makes up the complete blueprint sent to the factory.

| File | Role |
|---|---|
| `F_Cu` / `B_Cu` | Copper traces, top/bottom |
| `In1_Cu` / `In2_Cu` | Inner copper traces, invisible once the board is assembled |
| `F_Mask` / `B_Mask` | Soldermask (protective coating) |
| `F_Paste` / `B_Paste` | Solder paste |
| `F_Silkscreen` / `B_Silkscreen` | Silkscreen — printed text/graphics on the surface, purely visual |
| `F_Fab` / `B_Fab` | Component assembly drawing |
| `Edge_Cuts` | The board's cut-out outline |

---

## 🧰 Tool: gerbv

**gerbv** is a Gerber file viewer. It reads each file's instructions and draws them, visually reconstructing the board as it would come out of the factory. Each loaded file becomes a **layer** that can be shown or hidden independently in a side panel.

```bash
sudo apt install gerbv   # Debian/Ubuntu
gerbv *.gbr
```

---

## 🔍 Listing the Provided Files

```bash
ls
```

```
HadesMicro-B_Cu.gbr          HadesMicro-F_Fab.gbr
HadesMicro-B_Fab.gbr         HadesMicro-F_Mask.gbr
HadesMicro-B_Mask.gbr        HadesMicro-F_Paste.gbr
HadesMicro-B_Paste.gbr       HadesMicro-F_Silkscreen.gbr
HadesMicro-B_Silkscreen.gbr  HadesMicro-In1_Cu.gbr
HadesMicro-Edge_Cuts.gbr     HadesMicro-In2_Cu.gbr
HadesMicro-F_Cu.gbr
```

A board with **4 copper layers** (`F_Cu`, `In1_Cu`, `In2_Cu`, `B_Cu`) — an important detail: inner layers are the classic place to hide a modification, since they're invisible once the board is assembled and soldered.

---

## 🕵️ Method: Isolating Layers One by One

Overlaying every layer at once gives a useful overview, but it drowns out the details. The effective method is to **uncheck everything, then check a single layer at a time**, to spot anything that strays from its usual role:

- a copper layer (`*_Cu`) should only contain traces and pads — no readable text
- a silkscreen layer (`*_Silkscreen`) is expected to contain normal text (connector names, labels, logo)
- inner layers (`In1_Cu`, `In2_Cu`) should only contain routing, never anything "presentable"

---

## 🚩 Step 1 — An Anomaly in the Bottom Copper

Isolating `HadesMicro-B_Cu.gbr` alone, one thing immediately stands out: **readable text etched directly into the copper**, running alongside a connector.

A copper trace only serves to carry a signal from point A to point B — never to form readable letters. This text therefore has **no electrical function whatsoever**: it's the signature of a deliberate modification to the manufacturing file.

---

## 🧩 Step 2 — Text Cut Off by a Drill Hole

Zooming in on this text, it reads clearly character by character — but it stops abruptly right before a drill hole (one of the board's mounting holes), with no closing brace `}` in sight. The drilling process literally erased the portion of copper that sat there, taking the potential end of the text with it.

The natural first instinct: submit this fragment as-is, adding a closing brace yourself. **Bad idea** — the submission fails every time, whether pasted or typed by hand. The flag simply wasn't complete yet.

---

## 🔦 Step 3 — The Fragment Hidden in an Inner Layer

After checking `F_Cu` (nothing unusual found, despite a much denser routing), the right lead turns out to be isolating an **inner layer**: `In1_Cu`. A second text fragment shows up there, this time with a **clearly visible closing brace**.

This fragment confirms the method followed from the start: inner layers, invisible to the naked eye once the board is assembled, are the ideal place to hide this kind of addition — exactly what was suspected before even opening the first file.

---

## 🏁 Assembling the Fragments

The complete flag wasn't on a single layer, but **split across two distinct layers**:

| Layer | Fragment |
|---|---|
| `B_Cu` (bottom) | Start of the flag, cut off by a drill hole |
| `In1_Cu` (inner layer) | Rest and end of the flag, with the closing brace |

```
HTB{...}
```

Once the two pieces are stitched together in the right order, the submission goes through.

---

## 🗺️ Visual Recap

```
┌──────────────────────────────────────────────────────────┐
│  1. ls / gerbv *.gbr                                        │
│     → spot a 4-layer board (F_Cu, In1, In2, B_Cu)            │
├──────────────────────────────────────────────────────────┤
│  2. Uncheck everything, isolate each layer one by one          │
│     → never rely on the overlaid view alone                     │
├──────────────────────────────────────────────────────────┤
│  3. B_Cu isolated                                                │
│     → readable text etched in copper = anomaly                    │
├──────────────────────────────────────────────────────────┤
│  4. Zoom in on the text                                           │
│     → fragment cut off by a drill hole, no "}"                      │
├──────────────────────────────────────────────────────────┤
│  5. F_Cu isolated                                                    │
│     → nothing unusual despite dense routing                            │
├──────────────────────────────────────────────────────────┤
│  6. In1_Cu isolated                                                     │
│     → second fragment, with the closing brace                            │
├──────────────────────────────────────────────────────────┤
│  7. Fragments assembled                                                    │
│     → complete flag, submission accepted 🚩                                │
└──────────────────────────────────────────────────────────┘
```

---

## 🚀 Going Further

- **Real hardware trojans**: unlike this challenge, where the text is deliberately readable, a real hardware trojan aims to be **undetectable** — a discreet trace linking two sensitive points, a component nearly identical to the original but slightly altered. Detection then relies on comparison against a reference design, or automated netlist analysis tools.
- **Why inner layers are a weak point**: once a PCB is assembled and covered with components, visually inspecting an inner layer is nearly impossible without X-rays or destructive delayering — sabotage hidden there has a good chance of slipping through into production undetected.
- **Open-source supply chain risk**: this scenario illustrates a real-world risk — reusing an "open-source" design without verifying the integrity of the manufacturing files can be enough to introduce a flaw, even without touching a single line of firmware code.
- **Beyond readable text**: in a real audit, you're not looking for hidden text but for routing or component differences compared to a reference version — diffing two Gerber sets layer by layer (visually or programmatically) is a far more robust approach than eyeballing a board.

---

> 📝 **In one sentence:** simply stepping through a Gerber viewer layer by layer was enough to reveal that a flag — and, in a real-world scenario, sabotage — can be hidden anywhere on a printed circuit board, including split between a visible face and a copper layer that's completely invisible once the board is assembled.
