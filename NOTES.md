# Notes

### 2026-06-29
- Land the cold start so the error survives the round trip instead of being flattened.

### 2026-06-30
- Audit the input validation so a stale cache cannot outlive its source.
- Tighten the graceful shutdown so a failure names the thing that actually failed.
- Fix the test fixture so a truncated input is rejected rather than silently accepted.
