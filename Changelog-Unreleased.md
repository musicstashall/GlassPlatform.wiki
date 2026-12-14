<!-- Unreleased -->

### Installation and updates

* **GlassPlatform bundle update notices:** GlassSettings now reconciles saved offers against installed platform MSI versions before showing them, and displays the installed version from that same source so completed bundle updates are not reported as available.
* **OpenGlass Resources MSI retired:** Removed `OpenGlassResources-x64.msi` from Setup and release catalogs. GlassSetup now automatically cleans up legacy installations and leftover files during installation or maintenance.

### Added

* **Online OpenGlass resources:** When OpenGlass is installed, GlassSettings downloads reflection, material, and theme atlas collections on demand with integrity verification, supports individual cloud-download tiles and per-collection refresh, and removes applied DWM working copies when a collection is turned off.

### Fixed and improved

* **OpenGlass theme atlases:** Curated the atlas catalog to 12 working theme pairs with clean display names, removing broken entries and fixing layout margins and shadow corners.
* **Stylization atlas previews:** Native atlas thumbnails and the Stylization preview now render complete 1:1 DWM-scale windows with real frame borders, caption buttons, and drop shadows in larger 4-column collection cards.
