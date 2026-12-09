### Added

* **GlassSetup:** choose Russian or English before launching the wizard, with a clearer startup status. If WebView2 fails, the installer retries a limited number of times and retains the native fallback UI. After upgrading Windows 10 to Windows 11, GlassSettings offers to open the cached Setup to repair or update the installation.
* **GlassSettings:** startup modes for services and tasks—Automatic, Manual, and Disabled. A disabled service or task is never started as a side effect; the OpenGlass toggle retains its selected state while starting or stopping.
* **Window tint animation:** supported SWCA effects on Windows 10 and Windows 11 can smoothly transition tint when a window activates; duration can be set from 100 to 400 ms.
* GlassSettings now indicates settings that affect both windows and popup elements and provides related tooltips.

### Fixed and improved

* **Windows 10 backdrop:** restored backdrop application to Explorer windows; fixed dropdown opening and animation, including ComboBox lists and taskbar elements. Fixed transition-related black frames, gaps, and incorrect fills.
* **GlassSettings on Windows 10:** stabilized rendering of its own window in System, Acrylic, and Blur modes during startup, theme changes, and resizing, while retaining system constraints and an opaque fallback.
* **Windows 11:** added an Acrylic titlebar for supported SWCA Acrylic effects ET4/ET5.
* Fixed glass taskbar menus, including item highlighting and the main menu when opening nested menus. Fixed some opaque fills in menus, buttons, and dialogs; corrected Device Manager tree text. Fixed menu-bar background detection using current geometry on Windows 10 (build 18363, x64).
* Improved TaskbarCompat reliability: taskbar patching retries after startup failure, and menus are restored and the module unloaded correctly when the platform stops. Also fixed restoration of the system appearance for persistent tooltips after shutdown.
* Fixed MSI verification and maintenance on Windows 10 for components intended only for Windows 11; maintenance launch errors are now shown instead of silently ignored.
* Fixed the unsaved-settings indicator in GlassSettings on Windows 10, which could remain visible when nothing had changed.
* Improved Explorer compatibility with OpenGlass: preserve the frame and correctly apply/remove the Glass backdrop when the platform starts and stops.
* After a network failure during self-update, GlassSetup can retry the check or continue with the current Setup version. Integrity and signature checks for downloaded files remain mandatory.
