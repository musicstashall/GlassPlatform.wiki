<!-- Unreleased -->

### Added

* **Per-user reflection canvases:** generated reflection textures are isolated by Windows account and display configuration.

* **Platform debug symbols:** separate optional x64 and x86 MSI packages containing PDBs for Glass Platform modules. They can be selected manually and are not offered as required or recommended during first installation; updates are offered when newer symbols are available. OpenGlass and SecureUxTheme symbols are not included.

### Fixed and improved

* **Dynamic reflection colors:** Windows Accent and dark/light theme presets now refresh automatically when the corresponding setting changes.

* **Retrying checks and downloads in GlassSetup:** a unified compact retry-arrow button for download and catalog-verification errors, without a decorative circle. The arrow rotates slightly on hover; the reduced-motion setting is respected.
* **Unavailable packages:** cards retain their normal appearance and allow availability checks to be retried without special colors or global translucency.
* **Symbol maintenance:** symbol packages are included in installation, update, removal, and rollback planning alongside the release directory.
* **Dragged download cards:** The dragged card now mirrors the source card’s download progress and state in real time.

### Installation and updates

* **GlassSetup installing Glass and OpenGlass together:** after x64 and x86 components start successfully, publishing OpenGlass Resources no longer triggers a redundant host-recovery procedure. Removed a false warning about restarting an already-running component and an unnecessary wait of up to 60 seconds.
* **OpenGlass update warnings:** Risk warnings now follow the offered version, so a new version does not inherit the risk of the previously installed version.
* **OpenGlass startup:** After a selected install or update, Setup now attempts to start OpenGlass on older Windows versions too. The DWM guard is armed before startup; normal safety checks and quarantine still apply.

### Build and publishing

* Symbols are updated after Release builds of changed platform modules. DLL/EXE-to-PDB matches, package contents, and configuration are verified; unchanged packages are not repacked, while a full Rebuild recreates them.
* **Release publishing:** detailed history is maintained in the Wiki, with unreleased changes in Unreleased. After successful publication, verified entries are moved automatically to the version page; concurrent edits are protected against overwrites. GitHub Releases retain a short summary, important warnings, and links to the full history and version comparison.
