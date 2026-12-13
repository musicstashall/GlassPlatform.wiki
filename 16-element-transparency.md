# 16 · Element transparency: constant alpha for theme parts

The **GlassSettings → Glass → Root windows → Element transparency** row (`Alpha`, `0–255`) controls the background and frame alpha of the theme parts that GlassCore redraws through `DrawThemeBackground`. It is not a global window opacity: only push and split buttons, the ComboBox field and its drop-down button, tab bodies and edges, and UpDown counters receive the value. The ComboLBox list window belongs to the glass popup pipeline and is not part of this scenario.

```mermaid
flowchart LR
  UI["GlassSettings · Glass → Root windows<br/>Element transparency · Alpha 0–255"] --> REG["HKCU · Root\\\\Active | Root\\\\Inactive<br/>GlassDrawThemeConstantAlpha"]
  REG --> RES["Resolve per root state<br/>state subkey → Root\\\\ → 255"]
  RES --> PAINT["DrawThemeBackgroundWithConstantAlpha<br/>0 → PatBlt(BLACKNESS) · 255 → original<br/>1–254 → 32bpp DIB + AlphaBlend"]
  PAINT --> BTN["Push / split buttons"]
  PAINT --> COMBO["ComboBox field + drop-down button"]
  PAINT --> TAB["Tabs · GlassTabChromaThreshold"]
  PAINT --> UD["UpDown counters"]
```

## Scope

| Part | Hook | What becomes translucent |
|---|---|---|
| Push and split buttons | `ButtonHooks.cpp` | Theme background and frame of native push-like buttons |
| ComboBox | `ComboBoxControlHooks.cpp` | Field background, border, and drop-down button; **not** the separate list window |
| Tabs | `TabHooks.cpp` | Tab body and edge; the paper/chroma key is handled separately |
| UpDown | `UpDownHooks.cpp` | Counter background and frame |

Scrollbars use their own diff-mask path rather than constant alpha. The ComboLBox list receives its glass background from the popup sections (for example [09](09-registry) and [15](15-set-window-backdrop)); it is never described as permanently opaque.

## Registry and state resolution

The value is a `REG_DWORD` named `GlassDrawThemeConstantAlpha` under `HKCU\\\\Software\\\\StanislavKa\\\\GlassPlatform`:

| Location | Role |
|---|---|
| `Root\\\\Active\\\\GlassDrawThemeConstantAlpha` | Value for a root whose visual state is active |
| `Root\\\\Inactive\\\\GlassDrawThemeConstantAlpha` | Value for a root whose visual state is inactive |
| `Root\\\\GlassDrawThemeConstantAlpha` | Shared value and fallback for either state |
| absent | `255` (native, opaque) |

`Root\\\\SeparateActiveInactive` selects the branch. `1` enables per-state subkeys; `0` reads only `Root\\\\`; if the value is absent, the presence of state-specific subkeys enables the split automatically. In split mode the selected state subkey wins, and a missing subkey falls through to `Root\\\\`; if that is also missing, the default is `255`.

The active/inactive branch is chosen per root: GlassCore keeps a `WM_NCACTIVATE` snapshot in `ThemePaintRegistry` and falls back to a cached `GetForegroundWindow()` comparison before the first snapshot. The choice is therefore made for the top-level owner of the themed chrome, not for the process.

`GlassTabChromaThreshold` (`REG_DWORD`, `0–64`, default `5`, same Active/Inactive branches) sets the per-channel RGB tolerance for cutting the tab paper color out of the alpha surface. Raising it removes more of the native fill; lowering it keeps more of it.

## Rendering path

`DrawThemeBackgroundWithConstantAlpha` handles three cases:

- `0` — no offscreen buffer: the intersection of `pRect` and `pClipRect` is cleared with `PatBlt(BLACKNESS)`, leaving the glass below fully visible.
- `255` — no offscreen buffer: the original `DrawThemeBackground` is called directly, matching native rendering.
- `1–254` — the theme part is drawn into a 32bpp DIB and composited with `GdiAlphaBlend` using the value as `SourceConstantAlpha`. Buffers are capped at `4,000,000` pixels.

For tabs, the chroma pass runs even at `255`, because the paper color must be cut before the constant alpha is applied.

## Invalidation

Changing the value does not force a repaint by itself. On `WM_NCACTIVATE`, GlassCore posts a deferred themed-chrome invalidation only when the effective active and inactive alphas differ (including two different live-preview values from GlassSettings). If both states resolve to the same number, activation leaves the existing frame in place: the pixels would be identical.

## Related implementation

- `GlassCore/src/Subsystems/ThemePaintRegistry.cpp` — registry load, state snapshot, invalidation, preview pair
- `GlassCore/Include/Subsystems/ThemePaintRegistry.h` — defaults and effective-alpha API
- `GlassShared/src/RootSwcaRegistryQuery.cpp` — `Active`/`Inactive` → `Root\\\\` fallthrough
- `GlassShared/src/WinApiUtils.cpp` — constant-alpha DIB composition and chroma key
- `GlassCore/src/Hooks/ButtonHooks.cpp`, `ComboBoxControlHooks.cpp`, `TabHooks.cpp`, `UpDownHooks.cpp` — in-scope parts

Website: [docs.html · Element transparency](https://glass-platform.ru/docs.html#element-alpha) · [help.html · Element transparency](https://glass-platform.ru/help.html#elements)

← [15](15-set-window-backdrop) · [Home](Home)
