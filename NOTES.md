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
