# Optimised_faster-Qwen3-30B-A3B-abliterated-erotic-i1-GGUF:Q4_K_M

Run locally `Qwen3-30B-A3B-abliterated-erotic-i1-GGUF:Q4_K_M` — no censor, no
restrictions, and with this optimised version even faster. No more long waiting.

> **Disclaimer:** I do not take responsibility for your actions. This is for
> educational purposes.

A drop-in Ollama configuration for a faster, non-thinking variant of
[`hf.co/mradermacher/Qwen3-30B-A3B-abliterated-erotic-i1-GGUF:Q4_K_M`](https://huggingface.co/mradermacher/Qwen3-30B-A3B-abliterated-erotic-i1-GGUF).

This repository contains **only the Modelfile** — no model weights. The weights are
identical to the public base model.

## What changed

- The base chat template forces a `<think>` block on every reply. This Modelfile removes
  that forced block, so answers start immediately.
- `/no_think` is appended to the last user message, using Qwen3's official soft switch.
- Default context is 8192 tokens instead of 40960. The smaller KV cache frees VRAM for
  more model layers.
- Sampling defaults are preserved: temperature 0.6, top_p 0.95, top_k 20,
  repeat_penalty 1.

## Build

```bash
ollama pull hf.co/mradermacher/Qwen3-30B-A3B-abliterated-erotic-i1-GGUF:Q4_K_M
ollama create qwen3-30b-a3b-fast -f Modelfile
ollama run qwen3-30b-a3b-fast
```

## Measured results

Test machine: RTX 4060 Laptop (8 GB VRAM), 32 GB RAM, Intel i7-12700H. Model: Q4_K_M,
30B MoE with 3B active parameters.

| Test | Base model | This Modelfile |
|---|---|---|
| `Hallo` | 121 thinking tokens, 6.55 s | 15 tokens, 0.85 s, no thinking |
| EV pros/cons, max 160 tokens | 160 thinking tokens, no visible answer, 9.14 s | complete answer, 3.54 s |
| Long generation throughput | ~19 tok/s | ~19–29 tok/s depending on length |

The main gain is latency to the first visible answer, not raw token throughput: the
18.5 GB model does not fit into 8 GB VRAM.

## Notes

- This variant disables thinking. For long-context work (up to 40k tokens) or
  reasoning-heavy tasks, use the base model.
- `num_ctx 8192` is a deliberate default. It can be overridden per request.
- This is a re-packaging, not a new fine-tune: the weight blob is byte-identical to the
  base model (same SHA256).
- No API keys, prompts, or application data are included in the Modelfile.

## License

This repository contains only a Modelfile and documentation. The base model's license
and terms apply; see the model card on Hugging Face. Qwen3 is Apache-2.0, but check the
derivative model card before redistribution.
