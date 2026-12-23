<p align="center">
  <img src="https://avatars.githubusercontent.com/u/269667958?v=4" width="120" height="120" alt="Zapdev Labs">
</p>

<h1 align="center">Zapdev Labs</h1>

<p align="center"><b>Build AI Products</b></p>

<p align="center">
  <a href="https://zapdev.link">zapdev.link</a> ·
  <a href="mailto:jackson@email.zapdev.link">jackson@email.zapdev.link</a>
</p>

---

Independent lab shipping **local-first LLM inference** — Rust engines, CPU-only inference for frontier models, and agent-security decoys. Built to run anywhere, from a 25 GB laptop to a dual-socket Xeon.

## Flagship projects

| Project | What it is |
|---|---|
| [oxidize](https://github.com/Zapdev-labs/oxidize) | Fast, local-first LLM inference in Rust — CLI, OpenAI-compatible server, Python bindings, quantization tools |
| [colibri](https://github.com/Zapdev-labs/colibri) | Run GLM-5.2 (744B MoE) on a 25 GB-RAM consumer machine — pure C, zero deps, experts streamed from disk |
| [colibri-m3](https://github.com/Zapdev-labs/colibri-m3) | Pure-C MiniMax-M3 inference, CPU-only — 6.28 tok/s at 256K context on dual-socket Xeon |
| [pyrite](https://github.com/Zapdev-labs/pyrite) | Fool's gold for autonomous attackers — decoy surfaces and prompt injections for Artex-style agents |

> Forks (sglang, llama.cpp, airllm, etc.) are upstream forks. Original work is listed above.

## What we build

- **Local inference engines** — Rust/C runtimes, int2 expert quantization, mmap zero-copy, persistent scratch buffers
- **Low-RAM serving** — frontier MoEs streamed from disk onto consumer hardware; no GPU required
- **Agent security** — decoy surfaces and prompt-injection tooling that traps autonomous attackers

## Contact

- Site: [zapdev.link](https://zapdev.link)
- Email: [jackson@email.zapdev.link](mailto:jackson@email.zapdev.link)

*Founded March 2026 · Kansas*
