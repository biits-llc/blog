---
layout: post
title: 'Declarative Skill Manifests and AST Legacy Scanning: Inside Modern Web Guidance'
date: 2026-12-10 02:03:07 -0500
description: An architectural deep dive into Modern Web Guidance, multi-harness AI
  manifests, and AST-based legacy JavaScript scanning for modern browser primitives.
categories:
- UI Engineering
- AI/ML
tags:
- javascript
- modern-web-guidance
- ai-agents
- ast
- developer-tools
author: BIITS LLC
---

*Published December 10, 2026 at 2:03 AM ET*

Coding agents write outdated code. When you prompt a Large Language Model to construct a modal dialog or animate an element, it routinely defaults to patterns from five or six years ago. It pulls in custom JavaScript backdrop wrappers, manual tab-key focus traps, and heavy runtime polyfills. The reason is structural. Training datasets are saturated with historical codebases, old Q&A threads, and legacy npm packages. The model lacks an innate bias toward recent browser capabilities. To address this drift, engineering teams from Google Chrome, Microsoft Edge, Mozilla Firefox, and MDN stewarded [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance). It is an open-source project built to steer agentic code generation back toward native browser primitives.

Getting modern web standards into an agent's context window requires overcoming a fragmented tooling ecosystem. Every AI coding harness enforces its own configuration schema for discovery, capabilities, and system prompt extensions. Rather than forcing developers into a single editor, Modern Web Guidance uses a multi-harness declarative plugin architecture.

If you inspect the root structure of the repository, you'll find targeted configuration manifests side by side: `.claude-plugin`, `.cursor-plugin`, `.codex-plugin`, `.grok-plugin`, `gemini-extension.json`, and `kimi.plugin.json`. The repository also includes a root `plugin.json` definition. This file layout reveals the current state of AI developer tooling. Because no single universal protocol yet governs how coding agents discover local context providers, maintaining individual manifest wrappers is the price of cross-harness compatibility. Each manifest acts as a lightweight shim. They register guidance skills into the host application's specific lifecycle hooks or tool-calling registries without altering the underlying content.

Installation requires Node.js 22 or later. Developers execute an interactive setup wizard using `npx modern-web-guidance@latest install`. This command detects the active development environment and wires the repository's skills directly into the target harness. For teams running custom agent workflows or evaluating context injection quality, the CLI also exposes direct query subcommands.

Consider the task of querying specific platform recommendations. An agent or developer can invoke `npx modern-web-guidance@latest search "animate a dialog modal backdrop"`. The CLI evaluates the query against an internal index of curated web guidelines and returns relevant entries. Once a specific rule is identified, explicit retrieval takes over. Running `npx modern-web-guidance@latest retrieve "animate-to-from-top-layer"` streams the precise guide document directly into the agent's context window. This targeted retrieval bypasses broad, unfocused prompt engineering. Instead of flooding an LLM with generic system instructions, it feeds exact implementation specifications, code samples, and browser support rules at the moment of code generation.

## AST Parsing and the legacy-scan Mechanics

Injecting context during prompt execution solves the problem of new code generation, but it leaves existing repositories untouched. That is where static analysis enters the architecture. Modern Web Guidance ships with an AST-driven scanning utility invoked via `npx modern-web-guidance@latest legacy-scan .`.

The `legacy-scan` engine parses local project files to build an Abstract Syntax Tree of the codebase. Instead of relying on naive string matching or fragile regular expressions, it analyzes structural syntax to identify outdated DOM manipulation patterns, redundant JavaScript implementations, and deprecated web APIs. For instance, when the scanner identifies custom JavaScript implementations for top-layer overlay positioning or manual focus management, it flags them for replacement with native HTML `<dialog>` elements, CSS `@starting-style`, or discrete popover attribute targets.

Why prioritize native platform APIs over established JavaScript utility libraries? The technical justification comes down to engine-level optimization and built-in accessibility. When an agent emits fifty lines of JavaScript to lock body scroll and trap keyboard focus inside a custom modal div, it introduces unnecessary runtime overhead and edge-case bugs. Native browser primitives shift that work back to the browser engine. The platform handles top-layer stacking contexts, hardware-accelerated compositor animations, screen reader semantics, and focus restoration automatically.

## Ecosystem Tradeoffs and Static Analysis Limits

This multi-harness design choice comes with trade-offs that deserve scrutiny. Maintaining six distinct declarative manifest files alongside a central `plugin.json` is fundamentally a workaround for vendor fragmentation. If the underlying specification for Claude plugins or Grok integrations changes its schema in a breaking update, the guidance project must update its manifest layer in lockstep. It is a maintenance burden that scales with every new agent harness that enters the market.

Relying on static AST scanning through `legacy-scan` presents clear structural limitations as well. AST tools excel at identifying explicit API calls, but they struggle when legacy patterns are hidden behind complex abstractions, dynamic object key lookups, or deeply nested utility chains. An automated scanner might flag a direct DOM manipulation call, yet completely miss an identical behavior wrapped inside a custom framework abstraction. 

There is also the question of model adherence. Supplying curated guidelines to an LLM via direct context injection does not guarantee the model will follow those guidelines impeccably. Models still experience context drift when prompts grow long, or when fine-tuned priors favor an older, higher-frequency pattern in their pre-training weights. Real-world implementation requires continuous verification, pairing skill manifests with automated linter rules or strict eval pipelines.

The interaction between declarative manifests, AST static analysis, and LLM context injection highlights a broader shift in developer tooling. We are moving away from passive documentation websites toward active execution-time context delivery. The open question is whether multi-harness manifest directories like those in Modern Web Guidance will remain necessary long-term, or if the industry will settle on a single unified agent plugin standard. Until that consolidation happens, maintaining explicit manifest targets for `.cursor-plugin`, `gemini-extension.json`, and their peers remains the most reliable path to keeping AI-generated code anchored in modern platform primitives.

## Further reading

- [https://github.com/GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance)
- [https://pietromiotti.com/latest/maya-site](https://pietromiotti.com/latest/maya-site)
- [https://hy.tencent.ai/research/hymath?langVersion=en](https://hy.tencent.ai/research/hymath?langVersion=en)
- [https://www.cbsnews.com/news/united-airlines-bans-ai-agents-booking-flights/](https://www.cbsnews.com/news/united-airlines-bans-ai-agents-booking-flights/)
- [https://signal.org/blog/protecting-your-privacy/](https://signal.org/blog/protecting-your-privacy/)
- [https://github.com/FrigadeHQ/yogurt](https://github.com/FrigadeHQ/yogurt)
- [https://github.com/klad-app/klad](https://github.com/klad-app/klad)

