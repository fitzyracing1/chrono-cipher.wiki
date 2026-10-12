# ChronoCipher

ChronoCipher is an agent that uses wall-clock time as a secret to set every parameter of its decision logic. UTC fields and monotonic nanoseconds are packed, folded with SHA-256, and expanded with SHA-512 into thresholds, weights, temperament, verbosity, chaos, logic mode and the PRNG seed. The time itself is never printed. It uses the standard library only.

## Getting started

```bash
python3 chrono_cipher.py
```

Interactive commands: `refresh` (recapture the time and rebuild the personality) and `quit`.

The repo is a single file, `chrono_cipher.py`, with no tests and no CI. Note that this is a behavioural toy. Nothing in the code presents it as a cryptographic product.

MIT License. Copyright (c) 2026 Joshua Almeida
