# Sample Agent Rule Set (Alerts & Loop Guard)

Scope: Routing alert events and protecting continuous automation loops from bad tool calls or thrashing.

1. If `event.type == "ac_telemetry"` and `zone.temp_c > 26` and `loop.runtime_min >= 15`, call `set_ac_mode("cool")` once, unless `manual_override == true`.
2. Do not call `set_ac_mode("off")` during an active heat alert unless `compressor.fault == true`.
3. If `loop.retries >= 3` on the same tool call, pause execution and log `loop_backoff_triggered` instead of retrying immediately.
4. Only send `page_oncall` if `severity == "critical"` and `acked == false`; never page for `severity == "info"`.
5. If `metrics.error_rate > 0.05` for two consecutive checks, open `incident_ticket`, unless `maintenance_window == true`.
