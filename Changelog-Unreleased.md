<!-- Unreleased -->

### Installation and updates

* **GlassPlatform bundle update notices:** GlassSettings now reconciles saved offers against installed platform MSI versions before showing them, and displays the installed version from that same source so completed bundle updates are not reported as available.
* **OpenGlass Resources MSI retired:** Removed `OpenGlassResources-x64.msi` from Setup and release catalogs. GlassSetup now automatically cleans up legacy installations and leftover files during installation or maintenance.
* **GlassSymbols MSI retired in favor of on-demand symbol archives:** Removed `GlassSymbols-x64.msi` and `GlassSymbols-x86.msi` from Setup and release catalogs, with automatic cleanup of legacy installations during installation or maintenance. RSDS-verified full PDBs for the seven packaged native modules per architecture are now published as `GlassSymbols-x64.zip` and `GlassSymbols-x86.zip` in GitHub Releases (with SHA-256 verification in `version.json`) and downloaded on demand into `%SystemDrive%\Symbols` during crash analysis when symbol downloads are enabled.

### Added

* **Online OpenGlass resources:** When OpenGlass is installed, GlassSettings downloads reflection, material, and theme atlas collections on demand with integrity verification, supports individual cloud-download tiles and per-collection refresh, and removes applied DWM working copies when a collection is turned off.
* **Hybrid crash-dump reporting and report journal:** Added opt-in crash report generation on the System page (off by default) using an isolated native `DbgHelp` analyzer with optional Microsoft WinDbg (`cdb.exe`) integration, a dedicated WinDbg Install button, and embedded `GlassCrashSnapshotV1` platform context. Automatic report generation runs only from the platform host and saves `.report.txt` files into the dedicated `%LOCALAPPDATA%\GlassPlatform\Reports` directory; GlassSettings displays a crash report journal, an editable report viewer, a per-process minidump ignore list (`ignore.txt`), and a Send flow that opens the Report a problem dialog with the report file pre-attached.
* **Windows Notification Center integration:** Added an opt-in option to send Windows toast notifications when the platform host finishes generating a crash report or when updates are available for GlassPlatform, OpenGlass, or SecureUxTheme. GlassPlatform update notifications include an "Open changelog" action pointing to `https://glass-platform.ru/#changelog` alongside an "Install" action that launches `GlassSetup.exe`.
* **Offline PDB crash-report resolution:** Added Windows (`DbgHelp`) and cross-platform Python 3 offline symbol resolvers that verify exact RSDS GUID and Age before annotating `.report.txt` stacks (and raw `.dmp` snapshots) with function names, inline frames, and source file/line numbers.

### Fixed and improved

* **Application icons:** Changed application icons.
* **OpenGlass theme atlases:** Curated the atlas catalog to 12 working theme pairs with clean display names, removing broken entries and fixing layout margins and shadow corners.
* **Stylization atlas previews:** Native atlas thumbnails and the Stylization preview now render complete 1:1 DWM-scale windows with real frame borders, caption buttons, and drop shadows in larger 4-column collection cards.
* **Report a problem dialog layout and links:** Fixed the dialog footer divider to span edge to edge without horizontal insets, and added a direct GitHub issue link alongside the Telegram chat link when the feedback endpoint is unavailable.
* **Taskbar XAML VisualTree diagnostics and recovery:** GlassSettings now distinguishes a loaded TaskbarCompat module from a confirmed active XAML VisualTree session. Retries after failed `Advise` continue with a capped backoff until `Advise` succeeds or shutdown begins, and another retry is scheduled only after `Unadvise` succeeds; if callback detachment cannot be confirmed, session references are retained to prevent unsafe module unloading while XAML may still call the callback.
