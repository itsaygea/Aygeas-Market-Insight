# Dalamud API 16 readiness: Aygea's Market Insight

## Build check: 2026-12-05

- Plugin commit: [`efaceb9`](https://github.com/itsaygea/Aygeas-Market-Insight/commit/efaceb97936907025d604e3b55d5bd18f322b886).
- Stable Dalamud (API 15): built successfully.
- API 16 preview: did not compile unchanged. Tested distribution revision 7753 ([Dalamud commit `8dc1f50`](https://github.com/goatcorp/Dalamud/commit/8dc1f50e58bfabdd72278a007ca2be6ae350013d)) with .NET SDK 10.0.404.
- A scratch copy built with zero compiler errors after the changes below. The check used SDK 15.0.0 with local references to the preview's `Dalamud.Excel.Sheets.dll` and `Dalamud.Common.dll`. Packaging was disabled; the plugin was not tested in game. The local reference workaround is not a release configuration.

## Changes verified in the scratch build

| Area | Change |
| --- | --- |
| `Plugin`, `RecipeCache`, `VentureCache`, `UI/ConfigWindow`, `UI/ProfitScannerWindow` | Change `Lumina.Excel.Sheets` imports to `Dalamud.Excel.Sheets`. |
| `Plugin` | Change `Dalamud.Game.Network.Structures` to `Dalamud.Game.Marketboard.Network.Structures`. |
| `UI/TooltipHook` | Change the hovered-item handler from `OnHoveredItemChanged(object? sender, ulong itemId)` to `OnHoveredItemChanged(uint itemId)`. |

## Before release

- [ ] Apply the source changes on an API 16 preview branch and rebuild with the supported API 16 SDK, without the temporary assembly references.
- [ ] In game, verify market board lookups, tooltip updates when changing hovered items, recipe and venture data, and the profit scanner.
- [ ] Verify packaging and clean installation with the intended API 16 release. Keep the preview ZIP separate from the live release ZIP and shared Dalamud feed.

See the [Dalamud API 16 guide](https://dalamud.dev/versions/v16/) for preview changes. Recheck the API and toolchain before shipping.
