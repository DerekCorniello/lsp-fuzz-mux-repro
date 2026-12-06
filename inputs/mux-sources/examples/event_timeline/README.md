# event_timeline

Sort events by time and format them for reading.

Uses `std.datetime` for formatting and calendar fields, and `algorithm.sort`
from `std.dsa` to order the timestamps.

The timestamps are fixed constants. Calling `datetime.now()` would make the
output depend on the clock, so CI could no longer compare it with a known result.

Calendar accessors return a `result` because timestamp validity can vary
by platform.

```bash
mux run main.mux
```
