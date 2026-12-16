# gitip-crc-check design notes

These design notes explain why gitip-crc-check keeps its crc check report sorted, small and free of runtime dependencies.

Goals: crc check for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Hex digests may be upper or lower case for the same value, so the parser treats that case explicitly.
