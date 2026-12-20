<!-- Unreleased -->

### Added

- **Taskbar icon animations:** Added an icon animation option for the taskbar: three hover animation effects (Sway, Jump, Wave) plus two additional effects — an attention pulse and a bounce on app launch or activation.

### Fixed and improved

- **Crash reports:** Added evidence-based crash attribution that distinguishes Glass module presence from participation in the exception path. The report viewer suppresses report actions when a complete module inventory and recovered stack show no Glass involvement; incomplete or conflicting evidence remains inconclusive.
- **CrashGuard:** Guarded recursive VEH/UEF diagnostics and read-only process-map access; hardened minidump capture fallback.
- **WinDbg:** Fixed retry handling for interrupted downloads and inconsistent partial responses.
- **Standard ATL and Win32 controls:** Added support for standard `ATL:<Win32Class>` superclasses through existing Glass handlers and kept unrecognized custom `ATL:*` classes unchanged. Fixed rendering, background clearing, and stop restoration across standard Win32 and ATL controls, including preventing child controls from erasing siblings during background erasure.
