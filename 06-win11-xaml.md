# 06 · Explorer WinUI 3 IXDE (Zone 3/4) и 6 поверхностей TaskbarCompat

С Windows 11 адресная строка, вкладки Проводника и вся панель задач рисуются внутри
XAML Islands через `Microsoft.UI.Xaml` и DirectComposition (**IXDE**). `ExplorerCompat`
находит непрозрачные кисти в визуальном дереве (Zone 3/4), а `TaskbarCompat` управляет
6 поверхностями панели задач, режимом рамок и скруглением.

На сайте этот блок — интерактивный **3D-стек** в аксонометрии с переключением
«Разнесённый / Собранный». Mermaid не умеет изометрию, поэтому здесь тот же порядок
композиции передан стрелками от фронта к тылу (снизу вверх).

```mermaid
flowchart BT
  L1["01 · DWM CORE<br/>DWM Composition Backdrop<br/>Blur / Acrylic / Mica · EffectType 0..8"]
  L2["02 · WIN32 HWND<br/>ShellTabWindowClass · DirectUIHWND · Shell_TrayWnd<br/>WndCompat / GlassCore"]
  L3["03 · EXPLORER IXDE · ExplorerCompat<br/>Zone 4: Tabs + Sidebar<br/>Zone 3: CommandBar + AddressBar<br/>RestoreExplorerChrome()"]
  L4["04 · TASKBAR XAML · TaskbarCompat<br/>6 поверхностей · BorderDrawMode · CornerType"]

  L1 --> L2 --> L3 --> L4

  classDef system fill:#8b949e1a,stroke:#8b949e;
  classDef native fill:#1f6feb1a,stroke:#1f6feb;
  classDef xaml fill:#3fb9501a,stroke:#3fb950;
  class L1 system;
  class L2 native;
  class L3,L4 xaml;
```

## 6 поверхностей `TaskbarCompat`

| Поверхность | Содержимое |
|---|---|
| Widgets | виджеты слева |
| Start / TaskList | кнопка Пуск и список задач |
| SystemTray + Overflow | трей, часы, скрытые значки |
| Preview | превью задач (`LivePreview`) |
| Menu | контекстные меню панели |
| Tooltip | всплывающие подсказки |

## Режимы отрисовки

| Параметр | Значения | Смысл |
|---|---|---|
| `Tray\BorderDrawMode` | `0` — DWM / SWCA, `1` — XAML | кто рисует рамку панели |
| `Tray\Xaml\SeparateZones` | `0` — слитная, `1` — 3 зоны | разделение фона на зоны |
| `Tray\Xaml\CornerType` | `0..5` | 0 — системные 0 px, 1 — прямые, 2 — 8 px `ROUND`, 3 — 4 px `ROUNDSMALL`, 4 — 16 px (XAML only), 5 — `h/2` (pill) |

`kIncreasedCornerRadiusDip = 16`, `MaxRound = h/2`, `kZonePadXMaxRound = 12`.
Симулятор панели задач с живым переключением этих трёх параметров есть только на сайте.

## Self-heal TAP/Advise (12.12.2026)

Обход дерева патчит поверхности даже без TAP-сессии (записи пишутся в реестры
панелей), но стекло включает только `SetSite` → `Advise`. До 12.12 неудачный
`Advise` (`E_UNEXPECTED`/SEH в IXDE-потоке) оставляла патчи висеть без сессии:
повтор не запускался (`kTrayIxdeRetryTimerId` был без обработчика), а при стопе
платформы «пустой» стоп ничего не восстанавливал. Маркеры такой ситуации в логе:
`«WM_GLASS_TASKBAR_XAML_SHUTDOWN: пустой lParam, Taskbar TAP отсутствует»` +
`«Shutdown: nothing to stop»`; инцидент 12.12.2026 (explorer PID 9608) —
VTC-walk успел запатчить `MenuFlyout`/`HoverFlyout`, `Rectangle` остался pending.

Теперь при неудаче `SetSite`/`Advise` сессия (watcher + VTS) уходит в stash
(`g_pendingWatcher`/`g_pendingVts`), а `RetryPendingSession` повторяет `Advise`
таймером `kTrayIxdeRetryTimerId` с бэкоффом 2 → 20 с (2·2ⁿ, шаг ≤ 20 с):

- успех → сессия публикуется, флаг `IXDE_OK` уходит в `InjectMap` (точка «Task»
  зеленеет без перезапуска платформы, см. [14](14-glasssettings-ui-indicators));
- стоп платформы до успеха → `TakePendingSession()` забирает stash в
  `ShutdownActiveWatcher`: `RestoreAllFills` + `Unadvise` (defensive) + `Release`,
  затем COM drain — см. [10](10-unload).

Лог повтора: `«Повтор TAP/Advise после неудачного старта (self-heal)»`,
`«Retry: Advise/TAP не удался — попытка N …»`,
`«Retry: TAP не был установлен — повтор невозможен»`.

Источник: [docs.html · раздел 06](https://glass-platform.ru/docs.html) · ← [05](05-window-classifier) · → [07](07-appcontainer)
