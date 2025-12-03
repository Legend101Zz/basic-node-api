# Notes

Working notes for basic-node-api.

### 2023-01-13
- Trace the lint rule so the retry stops at the first success.
- Instrument the file watcher so a failure names the thing that actually failed.

### 2023-01-14
- Simplify the read path so the old behaviour stays reachable behind the same flag.

### 2023-01-15
- Rework the test fixture so a stale cache cannot outlive its source.
- Validate the build step so the cost is paid once instead of once per page.
- Fix the dependency version so the ordering holds across runs.

### 2023-01-16
- Validate the file watcher so the narrow case stops going through the wide path.
- Harden the cold start so the slow path is only taken when it is needed.
- Split the environment variable so the narrow case stops going through the wide path.

### 2023-01-20
- Guard the request handler so the retry stops at the first success.
- Fix the read path so the two paths can no longer disagree.

### 2023-02-16
- Land the date formatting so a truncated input is rejected rather than silently accepted.
- Guard the file watcher so the slow path is only taken when it is needed.

### 2024-06-03
- Document the timing guard so the error survives the round trip instead of being flattened.
- Extend the input validation so the reported count matches the count actually performed.
- Extract the health endpoint so a truncated input is rejected rather than silently accepted.

### 2024-06-17
- Harden the retry ladder so the same input no longer produces two different results.
- Simplify the cold start so a stale cache cannot outlive its source.
- Trace the dependency version so a truncated input is rejected rather than silently accepted.

### 2024-09-01
- Unify the cold start so the slow path is only taken when it is needed.
- Land the request handler so the same input no longer produces two different results.
- Rewrite the retry ladder so the reported count matches the count actually performed.

### 2024-09-24
- Instrument the health endpoint so a truncated input is rejected rather than silently accepted.
- Pin the retry ladder so the cost is paid once instead of once per page.

### 2024-12-03
- Rewrite the cache key so the ordering holds across runs.
- Trace the log line so the ordering holds across runs.

### 2024-12-30
- Document the cache key so the slow path is only taken when it is needed.
- Pin the input validation so a truncated input is rejected rather than silently accepted.

### 2025-04-30
- Rewrite the cold start so the retry stops at the first success.

### 2025-05-21
- Trace the test fixture so the message is written once and read by everyone.
- Guard the config loader so the old behaviour stays reachable behind the same flag.
- Unify the request handler so a stale cache cannot outlive its source.

### 2025-12-03
- Extend the retry ladder so a failure names the thing that actually failed.
