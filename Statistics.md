# Statistics

Optional local counters for container lifecycle and cleanup actions. View under Options > Statistics.

## Temporary Containers Section
- Containers Removed: Count of deleted temporary containers.
- Containers Active: Current number of existing temporary containers.
- Cookies Deleted: Total cookies purged via container cleanup.
- Cache Deleted: Aggregate size of cache data removed (human readable).

Toggle: “Collect local statistics for Temporary Containers” – enable/disable gathering.

## History Deletion Section (Visible only if feature active)
- Deletes History Containers Removed
- Deletes History Cookies Deleted
- URLs Deleted from History

Toggle: “Collect local statistics for Deletes History containers”.

## Reset Statistics
Click “Reset Statistics” to clear all collected counters (confirmation required). Does not affect existing containers or preferences.

## Performance Impact
Counters are lightweight; leaving them enabled has negligible cost. Disable if you prefer zero persistent metrics.

## Related
- [History Deletion Containers](History-Deletion)
- [Privacy](Privacy)
