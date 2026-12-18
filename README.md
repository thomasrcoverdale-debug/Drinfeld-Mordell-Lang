# Mordell–Lang for products of Drinfeld modules in generic characteristic

**Thomas Coverdale** · 18 December 2026 · Hexagon submission `2612.03831`

[Read the manuscript (PDF)](Drinfeld-Hexagon-GitHub.pdf) · [Download the Lean project (ZIP)](Drinfeld-Mordell-Lang-Lean.zip)

## What the formalization covers

The Lean proof covers **Theorem 1**, the finite-rank Denis–Mordell–Lang theorem for powers of a single Drinfeld module in generic characteristic. The mixed-product, quantitative and tensor-power extensions are outside its scope.

Appendix A explains how the formal proof differs from the argument in the main text. In the extracted project, start with `Paper.lean` for the statement of `Manuscript.theorem_one`. The project README maps the proof steps to source files and describes the dependency audit and kernel replay.

## Reproduce the verification

Extract the ZIP. With Git, elan, Lake and Python 3 available, run the following from the directory containing the extracted folder. The project uses Lean 4.19.0 and Mathlib v4.19.0. Fetching dependencies requires internet access.

```sh
cd Drinfeld-Mordell-Lang
lake update
lake exe cache get
lake env python3 verify.py
```

Appendix A gives the checksum for the 575 Lean source files. The archive also includes a file-by-file manifest, `SHA256SUMS`.

## AI disclosure

Thomas Coverdale directed the work through prompts. OpenAI’s ChatGPT and Codex generated the mathematics, manuscript and Lean formalization. See the manuscript’s AI use declaration for details on review and verification.
