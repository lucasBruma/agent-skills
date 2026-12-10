# Diagnose a missing synced record

Trace one affected record or day using the same source, time window and timezone across systems. Compare with a nearby working record when it isolates a difference.

| Boundary | Check |
| --- | --- |
| Source → shared store | Find the actual record in the store. Check type, source and timestamp. A source screen and permission settings each provide evidence about that screen only. |
| Store → client | Check permission for the record type, sync trigger, window, cursor or change token and filters. Distinguish an empty read, a failed read and a read that never started. |
| Client → API → storage | Compare what was sent, accepted and persisted. Verify counts and record identifiers even on success. Check deduplication, upsert matching and deletions separately. |
| Storage → display | Compare persisted data, the API response and the rendered result. Check device timezone, event versus ingestion time, day boundaries and filters. Verify platform-specific permission or date behavior in the running app. |

Trace the actual sync entry point, adapter, API and storage code at the affected version. Window, cursor and deletion rules can differ by record type. A successful sync may process zero records or only deletions. A short lookback can explain missed backfill. Investigate the initial miss separately.
