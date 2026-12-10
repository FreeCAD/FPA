# [LENS] KiCad Integration for LENS: 3D Board Viewing, Dual ECAD/MCAD Viewers, and STEP Export #110 - Work Completed

## Project Overview
This project aimed to bring KiCad PCB design files into the LENS collaboration platform: rendering `.kicad_pcb` boards as interactive 3D models in the existing viewer, adding KiCanvas as a second ECAD-native viewer, and reusing the existing STEP/STL/OBJ/FCStd export pipeline for the ECAD→MCAD handoff. Because LENS's processing engine is FreeCAD itself, KiCad support was added as a capability of the engine already running, through the KiCadStepUp (`kicadStepUpMod`) workbench. The original proposal can be found at: [FPA Grant Proposal #110](https://github.com/FreeCAD/FPA-grant-proposals/issues/110)

**Goals Achieved:**
- A `.kicad_pcb` uploaded to LENS now renders as an interactive 3D board with official-library component models and their real per-face colours — thumbnails, version history, share links, and the existing STEP/STL/OBJ/FCStd exports all work unchanged
- Added KiCanvas as a second, ECAD-native viewer with a viewer switcher on the model and share pages (schematic, layer, and net inspection), themed to the LENS look and feel and behind a feature flag
- Bundled KiCadStepUp and provisioned the ~5 GB KiCad 3D component library via a deployment-time download script into a named Docker volume, with a `KICAD_ENABLED` flag to turn the whole feature off
- Fixed the headless `kicad_parser` path upstream in `kicadStepUpMod` rather than in a LENS-local fork, so the fixes benefit the whole FreeCAD/KiCad community
- Rebuilt the LENS FreeCAD base image with CAM enabled, which the board-solid construction requires
- Documented KiCad file support, 3D library provisioning, and the KiCanvas feature flag
- **Beyond the proposal scope:** delivered *Future Enhancement #1* — project-local `${KIPRJMOD}` 3D model resolution — so boards whose footprints reference models stored alongside the board (rather than the official library) also render fully, with a clear warning when a model is missing

## Pull Requests Summary

### Ondsel-Server Repository

#### KiCad board upload, 3D path, and exports (Goals 1, 3)
- **[PR #90](https://github.com/FreeCAD/Ondsel-Server/pull/90)** - KiCad file-type whitelisting and upload/3D path
  - Whitelisted KiCad file extensions across upload validation and file/version handling
  - Accepted `.kicad_pcb` as a 3D model type, triggering the existing `CONFIGURE_MODEL` generation pipeline
  - Verified the full existing flow on KiCad boards: viewer, thumbnails, share links, version history, and the STEP/STL/OBJ/FCStd export options unchanged
- **[PR #94](https://github.com/FreeCAD/Ondsel-Server/pull/94)** - Fix KiCad scripting/exports and add a `KICAD_ENABLED` flag
  - Run-scripts and exports now work on boards (they run against the generated FCStd)
  - Added a `KICAD_ENABLED` deployment flag that turns the whole feature — and the ~5 GB library download — off

#### Per-face colour in the 3D viewer (Goal 1)
- **[PR #89](https://github.com/FreeCAD/Ondsel-Server/pull/89)** - Render per-face / per-material colours in the viewer
  - A PCB is the first model LENS handles where a single object legitimately carries dozens of colours; the viewer previously drew every object in one flat colour
  - Reads the full `ShapeAppearance` material list from FCStd and the per-face colours occt reports for STEP, and follows `App::Link` to the linked object for its colours
  - Applies to every FreeCAD and STEP model in LENS, not only KiCad boards
- **[PR #100](https://github.com/FreeCAD/Ondsel-Server/pull/100)** - Viewer fixes and three.js 0.186 upgrade
  - Upgraded three.js 0.150 → 0.186 with zoom-to-cursor and the new colour-space handling, so models keep their previous look
  - Highlights every mesh of a multi-solid component on selection (multi-part components previously highlighted partially)
  - Normalises object picking against the canvas rather than the window, so clicks select the correct object
  - Stopped the file page downloading and markdown-parsing every file, which froze on large models

#### KiCanvas dual viewer (Goal 2)
- **[PR #96](https://github.com/FreeCAD/Ondsel-Server/pull/96)** - Add KiCanvas as a second viewer for KiCad boards
  - Added a viewer switcher between the 3D view and KiCanvas on both the model and share pages
  - Vendored a pinned KiCanvas build, fed with a signed URL of the original uploaded file (no worker processing needed)
  - Themed the embedded viewer to the LENS Vuetify look and feel, including light and dark variants, and placed it behind a feature flag

#### Project-local component models — *Future Enhancement #1*
- **[PR #99](https://github.com/FreeCAD/Ondsel-Server/pull/99)** - Support KiCad assembly files (`${KIPRJMOD}` models + missing-model warnings)
  - Components placed from project-folder models carry a `SourceFile` property and are linked to their source file in LENS, like `App::Link` files
  - The worker's missing-model warnings are stored on the model and shown as a notice on the model page (`ModelWarnings.vue`), listing the affected footprints and model paths
  - A board's companion KiCad files (schematics, hierarchical sheets) kept in its folder are exposed as signed URLs and handed to KiCanvas as named inline sources, so the viewer shows the schematics next to the board

#### Documentation (Goal/Task 4)
- **[PR #95](https://github.com/FreeCAD/Ondsel-Server/pull/95)** - Document KiCad support
  - Documented KiCad support, the 3D library provisioning, and the feature flag
  - Documented project-folder models and the missing-model warnings

### FC-Worker Repository

#### KiCad board import via KiCadStepUp (Goal/Task 1)
- **[PR #11](https://github.com/FreeCAD/FC-Worker/pull/11)** - KiCad board import via KiCadStepUp
  - Bundled a pinned `kicadStepUpMod` into the FC-Worker image and provisioned the KiCad 3D component library into a named Docker volume via an idempotent download script
  - Extended `CONFIGURE_MODEL` to accept `.KICAD_PCB`, loading boards through the mod's headless `kicad_parser` path and uploading the result as `{modelId}_generated.FCSTD`
- **[PR #12](https://github.com/FreeCAD/FC-Worker/pull/12)** - Fix board solid, headless FCStd loading, arm64 sandbox, add `KICAD_ENABLED`
  - Built the board as a single solid (large speed-up), fixed loading of headless-saved FCStd files, ran the sandbox on arm64, and added the `KICAD_ENABLED` flag

#### Project-folder component models — *Future Enhancement #1*
- **[PR #14](https://github.com/FreeCAD/FC-Worker/pull/14)** - Load project-folder component models (`${KIPRJMOD}`)
  - Before converting a board, downloads the `${KIPRJMOD}` and board-relative component models it references from the board's LENS folder, reusing the directory walk that linked assembly files use
  - Classifies each model that cannot be loaded (project file not uploaded, library not configured, WRL-only, file not found) with the affected footprints, and reports them to the backend as `generationWarnings`
  - Marks each placed component with a `SourceFile` property so the viewer can link it back to its file in LENS

### Upstream: kicadStepUpMod (easyw/kicadStepUpMod)
- **[PR #281](https://github.com/easyw/kicadStepUpMod/pull/281)** - Headless import and modern board format fixes (8 commits)
  - The proposal assumed `kicad_parser` would run in console mode as-is; it did not, and fixing that exposed parsing bugs the GUI path had been masking
  - Added headless import, per-face colours read straight from the component STEP files, `${KICAD*_3DMODEL_DIR}` and `kicad-embed://` model resolution, and modern board-format handling (layers by name, `stroke.width`, footprint `property` fields — without which recent boards lost their outline entirely)
  - Fixed upstream rather than in a LENS-local fork; GUI behaviour is unchanged

### Supporting: FreeCAD base image (amrit3701/docker-freecad-cli)
- **[Commit be55111](https://github.com/amrit3701/docker-freecad-cli/commit/be55111e1934125504135756de108ab12afa861f)** - Rebuild FreeCAD 1.0.2 images with CAM enabled
  - `kicad_parser` builds the board solid through `Path.Area`, which the LENS FreeCAD image did not ship — it had been compiled with `-DBUILD_CAM=OFF`
  - Rebuilt the 1.0.2 Debian and Ubuntu images with CAM enabled

## Total: 11 Pull Requests
- **Ondsel-Server:** 7 PRs
- **FC-Worker:** 3 PRs
- **kicadStepUpMod (upstream):** 1 PR
- Plus a CAM-enabled rebuild of the FreeCAD base image (`docker-freecad-cli`)

## Key Achievements

### 3D Board Viewing (Goal 1)
✅ A `.kicad_pcb` uploaded to LENS renders as an interactive 3D board in the existing viewer
✅ Official-library component models load with their real per-face colours
✅ Thumbnails, version history, and share links function identically to FreeCAD models
✅ Per-face / per-material colour rendering benefits every FreeCAD and STEP model, not only KiCad boards

### Dual ECAD/MCAD Viewer (Goal 2)
✅ KiCanvas added as a second viewer with a switcher on the model and share pages
✅ Schematic, layer, and net inspection via KiCanvas, fed the original uploaded file through a signed URL
✅ Themed to the LENS look and feel in light and dark, behind a feature flag

### KiCad-Aware Exports (Goal 3)
✅ Existing STEP/STL/OBJ/FCStd exports work on KiCad boards with no new export code
✅ Run-scripts and macros work on boards, against the generated FCStd

### Worker and Infrastructure
✅ Pinned `kicadStepUpMod` bundled into FC-Worker; ~5 GB 3D library provisioned via an idempotent download script into a Docker volume
✅ Board built as a single solid for a large speed-up; headless FCStd loading and arm64 sandbox fixed
✅ `KICAD_ENABLED` flag turns the whole feature and the library download off
✅ Headless import fixed upstream in `kicadStepUpMod` (#281) for the wider community
✅ FreeCAD 1.0.2 base image rebuilt with CAM enabled

### Project-Local Models — Future Enhancement Delivered
✅ `${KIPRJMOD}` and board-relative component models downloaded from the board's LENS folder and rendered
✅ Missing models classified and surfaced as a notice on the model page, rather than silently dropped
✅ Components linked back to their source files in LENS; companion schematics shown next to the board in KiCanvas

### Documentation
✅ KiCad file support and supported versions documented
✅ 3D library provisioning and the `KICAD_ENABLED` / KiCanvas feature flags documented
✅ Project-folder model layout and missing-model warnings documented

**Status:** All tasks from the grant proposal completed successfully, plus the first *Future Enhancement* (project-local `${KIPRJMOD}` model resolution) delivered.
