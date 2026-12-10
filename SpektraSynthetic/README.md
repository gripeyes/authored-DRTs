# SpektraSynthetic — authored Display P3 views

Baked 2026-10-27 from the accepted 0.8.4 photographic mathematics, using the installed native Nuke Metal exporter. The subsequent 0.8.5 OFX changes preset menus and the fresh-node display default; all 13 saved bake recipes reproduce their earlier native output exactly.

## Use

Load `../config-acescg-ocio2.4.ocio` as the custom OCIO configuration in Houdini/Nuke. Keep rendering/compositing in **ACEScg**. Choose **Display P3 - Display**, then a **SpektraSynthetic - …** view. P3 is now the first/default active display; Clean Neutral is its default view. Existing ACES/OpenDRT/JP2499/Proper Film views and other active displays are retained. The separate Rec.2020 config is unchanged by this task.

The configuration converts its scene reference to the CLF's **linear AP0** input through the existing ACES colour spaces. Each CLF produces **encoded Display P3**, with no second DRT or display encoding. Files must remain alongside the config in this `SpektraSynthetic` folder. Restart/reload the application's OCIO configuration to discard cached menus.

All 13 views use **129³ float CLF tables**, tetrahedral interpolation, and the existing signed log1p allocation with **[-256,+256] per AP0 component**. Values outside that range reach endpoints. The automatic exporter omits grain, spatial optics/DIR, glare, automatic exposure and local Dodge & Burn. The corresponding manifests list active omissions and retain each original numeric snapshot.

## Formation policy

No blanket Full-range Synthetic v3 initialization was applied after loading a look. **Clean Neutral already uses that v3 foundation.** The other looks carry their own authored negative/paper settings; replacing those with v3 would change their identity. Neutral2 keeps its saved Arctic reconstruction and Colour adaptation settings. The other requested looks keep their saved Hanatos reconstruction and adaptation-off setup. Only input AP0 and output Display P3 were explicitly imposed for every bake. Ordinary OFX look application still preserves the destination's colour-management settings; these manifests make the bake's otherwise ambiguous setup explicit.

## Validation and approximation

All exact-lattice comparisons are within **1.8e-6 encoded channel value**, validating shaper/table ordering and bake routing. Config ACEScg→P3 processors are numerically identical to explicit ACEScg→AP0→CLF evaluation on 300 signed/HDR test colours. Nuke 17.0v1 / OCIO **2.4.2** loads and resolves all 13 views, and verifies P3-only placement/defaults. The 0.8.5 preset/default change leaves all 13 saved native grades RGBA bit-identical.

This remains a sampled approximation, not exact equivalence to the OFX over all colour space. Below are errors against native pointwise renders on one real RAW-derived cyan-fabric/skin plate (SE18, bounded 320×240 proxy). They are absolute encoded **P3 channel** differences, not perceptual delta-E or full-resolution/optics claims. Neutral2 has a large localized maximum; Electric Burgundy has broader errors. Inspect intended imagery before choosing these as a final rendering view. Native OFX remains the reference.

| View | Mean | 99th percentile | Maximum |
|---|---:|---:|---:|
| Clean Neutral | 0.000070 | 0.000234 | 0.001343 |
| Neutral2 | 0.000179 | 0.000597 | 0.246843 |
| Electric Burgundy | 0.005055 | 0.033187 | 0.068582 |
| Cobalt Copper | 0.000294 | 0.001943 | 0.016661 |
| Aubergine Porcelain | 0.001841 | 0.012239 | 0.024863 |
| Mineral Umber | 0.000437 | 0.002916 | 0.009587 |
| Pewter Crimson | 0.000309 | 0.002793 | 0.005635 |
| Amber Deepwater | 0.000322 | 0.003208 | 0.016236 |
| Vermilion Carbon | 0.001178 | 0.012058 | 0.024317 |
| Garnet Shadow | 0.000161 | 0.001140 | 0.078036 |
| Petrol Nocturne | 0.000039 | 0.000227 | 0.003005 |
| Olive Ember | 0.000136 | 0.001053 | 0.012835 |
| Wine Cyan | 0.000719 | 0.005434 | 0.024376 |

`collection-native-vs-clf.jpg` compares native and baked results; for ordinary image viewing this contact sheet alone is converted P3→sRGB. Neither the CLFs nor test EXRs have that conversion baked into them. `verification.json` retains signed/HDR/neutral/chromatic/lattice metrics. `collection.json` identifies every CLF and companion manifest; each includes the source preset hash, full original settings and omitted effects.

## OFX menu/default update

Personal installed OFX is now **0.8.5**: fresh nodes default to Display P3, but explicit scene choices remain editable and presets preserve them. Silver Study is removed from all four look/module menus and resources, archived privately outside the plugin. Menu order is None; Clean Neutral; Neutral2; the four authored series alphabetically within each series; earlier studies; artist grades with Eye 01–08 together; legacy looks. Existing labels are retained for Nuke scene restoration. Removing Silver shifts integer menu indices; external scripts should select by label, not a hard-coded index. Grade parameter values/animation are independent and unchanged.

Backups: `~/Library/Application Support/spektrasynthetic/installations/0.8.4/backup/` (previous bundle), `installations/0.8.5/authored-DRTs-acescg.before.ocio` (exact config before this task), and `retired-presets/s03_silver_study.spkpreset`.

## Neutral / Dense addition — 0.8.6

**SpektraSynthetic - Neutral Dense** is now available under **Display P3 - Display**, immediately after Clean Neutral. The collection now contains 14 views. Clean Neutral remains the default, all 13 prior CLFs are unchanged, and all 106 previous display/view processors retain identical tested output.

Dense uses its own saved neutral formation: negative shadow separation 0.16, paper density 1.85, contrast 1.6 and midtone-matched paper speed -0.8439641091001606. It retains the Clean starter's Full-range Synthetic v3 foundation; no initialization overwrites its authored changes. Its saved colour-adaptation master is off, matching the reviewed Dense/Clean comparison. The bake does not inherit an arbitrary open node's setup.

129³ CLF, signed AP0 input allocation [-256,+256], encoded Display P3 output and automatic non-pointwise exclusions match the existing collection. `neutral_dense_DisplayP3.json` records the exact snapshot; `neutral_dense-validation.json` records independent OCIO comparisons. Like the other views, it remains a finite-domain sampled approximation to the native OFX, not a lossless transform across unrestricted signed/HDR input.

Config backup before this addition: `~/Library/Application Support/spektrasynthetic/installations/0.8.6/ocio-backup/`. Reload the OCIO config or restart the host to refresh cached views.

Dense validation: exact lattice maximum 4.92e-7; real SE18 photographic proxy mean 0.0000633, p99 0.000275, maximum 0.000668 encoded P3 channel error. Extreme random signed/HDR probes have a much larger maximum 0.615 and p99 0.117; the sampled transform must not be described as uniformly accurate for arbitrary synthetic input. Nuke 17.0v1 / OCIO 2.4.2 resolves all 14 P3 views. New config routing is identical to explicit ACEScg→AP0→CLF evaluation on the tested 300 signed/HDR colours.
