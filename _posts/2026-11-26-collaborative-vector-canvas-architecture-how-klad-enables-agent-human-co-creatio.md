---
layout: post
title: 'Collaborative Vector Canvas Architecture: How Klad Enables Agent-Human Co-Creation'
date: 2026-11-26 20:07:57 -0500
description: Explore Klad's Rust architecture, replacing pixel diffusion with structured
  stroke primitives for real-time human and AI agent co-creation.
categories:
- UI Engineering
- AI/ML
tags:
- klad
- rust
- mcp
- vector graphics
- agentic ui
author: BIITS LLC
---

*Published November 26, 2026 at 8:07 PM ET*

Most visual tools designed for artificial intelligence rely on generative diffusion models. When a user asks an image generator to adjust a single character's sleeve or modify a background tree, the model generates an entirely new grid of pixels. You roll the dice, hope the random seed preserves the rest of the image, and start over if it fails. [Klad](https://github.com/klad-app/klad), a 2D painting and animation application built for real-time visual collaboration between human artists and autonomous coding agents, takes a fundamentally different path. Instead of operating on flat raster grids, Klad preserves artwork as structured, parametric primitives that both human hands and software agents edit concurrently.

This architectural decision changes how human and synthetic creators interact. When an AI agent executes a drawing command in Klad, it does not output a PNG file or modify a pixel buffer. It emits discrete stroke paths, pressure values, brush selections, color parameters, and fill boundaries. Because every element on the canvas remains structured data, either participant can select, move, recolor, or erase a single line hours after it was drawn.

## Beyond Pixel Rerolling: Granular Vector State vs. Raster Diffusion

Traditional generative image workflows treat creative output as immutable pixel matrices. If an agent creates an illustration and a human designer notices a single stroke out of place, fixing it inside a standard diffusion pipeline requires inpainting masks or prompt tweaking. Neither approach guarantees that surrounding regions will remain unchanged. The underlying state of the image is lost the moment generation finishes, leaving behind only RGB color channels on a fixed grid.

Klad replaces pixel generation with a structured vector state model. Every path on the canvas carries a distinct identity, complete with geometric control points, pressure profiles, brush settings, layer designations, and color definitions. Fills are stored as explicit bounded regions linked to surrounding geometry rather than flooded pixel clusters.

This granular representation makes editing non-destructive. A designer using Klad can select an agent-drawn element, adjust its curve points, change its stroke weight, or reassign its color without re-rendering adjacent artwork. If an agent draws a character with five fingers and one looks deformed, the human user or the agent can target that specific stroke entity and correct it. The rest of the composition remains untouched because the canvas runtime operates on a graph of discrete primitives rather than a flat image frame.

## Dual-Engine Interface: Native Pen Input and Agent Protocols

Collaboration requires both participants to manipulate the exact same underlying primitives, even though their inputs originate from entirely different physical and digital interfaces. For human creators, Klad runs as a native application with direct hardware bindings. On macOS, it reads pen pressure and tilt vectors directly from drawing tablets, translating physical stylus input into structured stroke objects in real time.

For software agents, Klad exposes programmatic control interfaces. Agents running Claude Code, Codex, or Claude Desktop interact with the canvas runtime through the `klad` command-line tool or via the Model Context Protocol (MCP). Rather than inspecting raw screen pixels through vision models alone, an agent can query the current visual state, construct vector paths, and issue discrete drawing calls using identical brush and layer structures.

Because human pen hardware and agent software commands emit the exact same primitive data types, neither input source holds a privileged status within the canvas engine. An agent can initiate a line work outline, a human artist can shade it using stylus pressure sensitivity, and the agent can subsequently apply vector fills to the defined regions. The canvas runtime merges these edits into a single shared document state without flattening the history or coercing vector strokes into pixel layers.

## Rust Runtime, Stroke History, and Deterministic Replay

The execution architecture of Klad is implemented in Rust, structured across modular crates in the `crates/` directory and declared via `Cargo.toml`. Rust provides the memory safety and execution performance required to render parametric brush paths at low latency while handling concurrent input streams from local pen hardware and external agent process sockets.

A core feature of this engine is its execution log. Klad records every stroke, vector point modification, color change, and layer reordering event as an append-only sequence of immutable events. This stroke-by-stroke execution history serves two primary technical purposes:

Deterministic replay forms the first utility. Because artwork is stored as an ordered log of parametric draw commands rather than a final pixel snapshot, the entire creation process can be replayed from start to finish. Users can view the step-by-step assembly of an illustration on `klad.studio` or step backward and forward through creation history to inspect how an agent constructed a specific element.

Timeline-based animation forms the second utility. The structured event record provides the primitives necessary for 2D animation. Interpolating between vector keyframes or replaying stroke sequences over time allows creators to generate animated assets without manually redrawing intermediate raster frames.

The project maintains cross-platform support across desktop operating systems. While native pen pressure and tilt hardware integration is tailored for macOS, where pre-built binaries are distributed, the underlying Rust codebase builds and passes its automated test suite on Linux and Windows targets on every code commit.

## Tradeoffs, Licensing, and the Limits of Programmatic Drawing

Despite the structural advantages of vector primitives, Klad highlights several technical tradeoffs inherent to code-driven visual synthesis. Large language models struggle with precise spatial reasoning. While an agent can easily emit structured commands to draw basic geometric primitives, chart axes, or algorithmic patterns, asking an agent to draw a natural human hand or an expressive organic line purely through spatial coordinates requires substantial contextual guidance.

Without real-time visual feedback loops, agents rely heavily on coordinate math, which can lead to awkward line placements or over-engineered path data. Integrating tooling like [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) helps developers structure agent interfaces for modern platform standards, but in visual domains, agent performance depends entirely on how efficiently software exposes state to the context window. Feeding thousands of raw vector points into an LLM context window quickly exhausts available token budgets, forcing developers to balance path granularity against context cost.

Licensing presents another consideration for engineering teams evaluating adoption. Klad is released under a source-available license rather than an open-source license. While individual developers can build and run the application freely from source for personal projects, commercial use inside companies with annual revenues exceeding 500,000 euros requires a commercial license.

The shift from pixel generation to primitive-level vector manipulation shifts the central problem of agentic design from model inference to spatial state management. As agentic protocols like MCP gain adoption across interactive applications, developer tools must move beyond simple command execution to provide context-efficient representations of complex vector graphs.

## Further reading

- [https://github.com/klad-app/klad](https://github.com/klad-app/klad)
- [https://pietromiotti.com/latest/maya-site](https://pietromiotti.com/latest/maya-site)
- [https://www.cbsnews.com/news/united-airlines-bans-ai-agents-booking-flights/](https://www.cbsnews.com/news/united-airlines-bans-ai-agents-booking-flights/)
- [https://signal.org/blog/protecting-your-privacy/](https://signal.org/blog/protecting-your-privacy/)
- [https://github.com/GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance)
- [https://github.com/FrigadeHQ/yogurt](https://github.com/FrigadeHQ/yogurt)
- [https://www.anthropic.com/research/provable-inference](https://www.anthropic.com/research/provable-inference)
- [https://github.com/finic-ai/kairos](https://github.com/finic-ai/kairos)

