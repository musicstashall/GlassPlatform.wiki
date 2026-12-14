<!-- Unreleased -->

### Installation and updates

* **GlassPlatform bundle update notices:** GlassSettings now reconciles saved offers against installed platform MSI versions before showing them, and displays the installed version from that same source so completed bundle updates are not reported as available.

### Fixed and improved

* **Bundled OpenGlass theme atlases:** Curated the bundled atlas catalog to 12 working `.png` + `.png.layout` pairs with clean display names (removing 9 broken, opaque, or orphan atlases), repaired signed layout margins in *Windows 7 Aero*, *Windows 7 Aero Square*, and *Windows Vista Aero*, removed empty placeholder entries in *Windows Vista Aero* and *The Red Theme*, and repaired mismatched side shadows in *Crystalight Flat* and *Crystalight Skewed* so all four shadow corners join cleanly.
* **Stylization atlas previews:** Native atlas thumbnails in GlassSettings now render complete 1:1 DWM-scale closed windows (top, side, and bottom frames, caption buttons, and all four real atlas drop shadows without dark rounded-corner artifacts) in larger 4-column collection cards, and the Window layer of the Stylization layered preview now displays the real window frame and overflowing atlas shadows instead of a synthetic card border and `ThemeShadow`.
