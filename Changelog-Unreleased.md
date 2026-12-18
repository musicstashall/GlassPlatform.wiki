<!-- Unreleased -->

### Fixed and improved

- **Crash reports:** Added evidence-based crash attribution that distinguishes Glass module presence from participation in the exception path. The report viewer suppresses report actions when a complete module inventory and recovered stack show no Glass involvement; incomplete or conflicting evidence remains inconclusive.
- **CrashGuard:** Guarded recursive VEH/UEF diagnostics and read-only process-map access; hardened minidump capture fallback.
- **WinDbg:** Fixed retry handling for interrupted downloads and inconsistent partial responses.
