### Added

* **GlassSettings · Related Support section** with links to help, feedback, project support, and issue reporting. Personal Telegram profile links were replaced with the project's user group.
* **Recommended Settings card** on the Overview page, providing quick access to three recently changed settings sections. Simple page navigation is excluded.
* **Project Support dialog with QR codes**, opened from the Overview card. A website link remains available if images cannot be loaded.
* Added **Show in folder** to **Processes → Crash dumps**, opening File Explorer with the file selected.

### Fixed and improved

* **GlassSettings on Windows 11:** fixed switching the window material when changing between light and dark themes. The window background now changes in sync with its cards, without restarting the app.
* **GlassSetup:** fixed signature verification during self-update when using the project's self-signed certificate. File integrity and signer-certificate matching checks remain in place.
* **Installer and uninstaller:** restored two-stage release of locked modules. Retry requests another unload; if that is insufficient, the user can proceed to close the blocking processes. Explorer is never terminated forcibly. Actions require user consent; if files cannot be released, the user can continue with a warning that a reboot will be required.

### Limitations

* **Sending feedback from GlassSettings is not yet available.** The dialog shows a notice with a link to the project's Telegram chat; sending data and attachments is disabled.
