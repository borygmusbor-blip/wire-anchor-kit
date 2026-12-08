# Compressed Sample Agent Rules (Mark I & Mark II)

## Mark I
1. If `event.type == "ac_telemetry"`, `zone.temp_c > 26`, and `loop.runtime_min >= 15`, call `set_ac_mode("cool")` once unless `manual_override == true`.
2. During an active heat alert, do not call `set_ac_mode("off")` unless `compressor.fault == true`.
3. If `loop.retries >= 3` on the same tool call, pause execution and log `loop_backoff_triggered` instead of retrying immediately.
4. Send `page_oncall` only if `severity == "critical"` and `acked == false`; never page when `severity == "info"`.
5. If `metrics.error_rate > 0.05` across two consecutive checks, open `incident_ticket` unless `maintenance_window == true`.

## Mark II
Scope: Alert routing and loop protection for tool calls and AC telemetry.
A1 = set_ac_mode
A2 = active heat alert (`event.type == "ac_telemetry"` and `zone.temp_c > 26`)

1. If A2 and `loop.runtime_min >= 15`, call A1("cool") once unless `manual_override == true`.
2. During A2, do not call A1("off") unless `compressor.fault == true`.
3. If `loop.retries >= 3` on the same tool call, pause and log `loop_backoff_triggered` instead of immediate retry.
4. Call `page_oncall` only if `severity == "critical"` and `acked == false`; never for `severity == "info"`.
5. If `metrics.error_rate > 0.05` for two consecutive checks, open `incident_ticket` unless `maintenance_window == true`.
