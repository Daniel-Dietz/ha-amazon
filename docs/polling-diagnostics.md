# Polling diagnostics

The per-config-entry timestamp sensor `next_update` has diagnostic entity
category and estimates the next automatic update from the current scheduling
cycle plus the coordinator interval. Republishing cached parcels after Home
Assistant starts also resets that schedule. It does not retrieve the account
again or advance the existing `last_update` successful-retrieval timestamp. An unknown estimate is distinct from a failed
coordinator update (unavailable). `poll_paused` is true only when automatic
polling is disabled or the coordinator has no update interval; the overnight
quiet window is not a pause. The timestamp is an estimate, not the exact
scheduler deadline, and consumers should allow for scheduling delays and
backoff. Do not treat a forecast alone as proof of successful retrieval.

The timestamp and pause marker are account-specific. A dashboard can compare
its current time with the estimate plus a grace period and separately check
the last successful update and current sensor availability. No polling
frequency, authentication behavior or carrier requests are changed.
