[README.md](https://github.com/user-attachments/files/36202902/README.md)
# Spectral Confocal Segmentation &amp; Spectra Pipeline

MATLAB pipeline that:

1. Reads images **directly from Leica `.lif` files** (via Bio-Formats +
   direct binary/XML parsing of the embedded Leica metadata) — no TIFF
   export/collation step, no folder-naming convention required.
2. Automatically recovers, per channel, from the acquisition metadata:
   - **Emission wavelength** (range `[begin, end]` and midpoint) — derived
     from the active detector's spectral band for that sequence.
   - **Excitation wavelength(s)** — laser line(s) whose light-source shutter
     is open AND whose AOTF intensity is non-zero for that sequence.
   - Whether a channel is **brightfield/transmission** (no spectral band).
3. Runs a **consistency check** across every selected series before any
   processing: all series must share the same number of channels and the
   same per-channel emission/excitation layout, since one role assignment
   and one spectral grouping is applied to the whole batch. Mismatches stop
   the run with a clear report rather than silently mislabeling channels.
4. Lets you pick which frame is brightfield (BF) and which frame(s) are used
   for fluorescence-based segmentation, via a montage + metadata table.
5. **Automatically groups** the remaining channels into spectral groups by
   their active excitation wavelength(s) (e.g. one group per excitation
   line), then lets you review/rename/edit that grouping before continuing.
6. Segments features of a user-defined target size using **Cellpose 3**
   (via MATLAB's Python bridge), subject to a circularity/size filter.
7. Extracts per-ROI spectra for each spectral group, computes spectral
   phasors, and saves per-sample and combined outputs.

This is a generic, dye/species-agnostic release: nothing in the pipeline
assumes a particular sample type, label, or fluorophore. All
size/shape/spectral parameters are either read from instrument metadata or
set through a GUI — there is no hard-coded species/dye lookup table.

## Requirements

- MATLAB with **Image Processing Toolbox**.
- MATLAB's Python integration (`pyenv`) configured to point at a Python
  environment with `numpy` and `cellpose` (v3) installed.
- (Optional) `umap-learn` in that same Python environment if you want to use
  `dimred_runUMAP.m`.
- The [Bio-Formats](https://www.openmicroscopy.org/bio-formats/downloads/)
  MATLAB toolbox (`bfmatlab`) **and** `bioformats_package.jar` on the
  MATLAB/Java path (`addpath(...)` for the `.m` files, `javaaddpath(...)`
  for the `.jar`). The pipeline checks for both at startup and gives setup
  instructions if either is missing.
- Input files must be Leica `.lif` files acquired with a **sequential
  scan** (`LDM_Block_Sequential`), since emission/excitation recovery
  depends on that structure. Non-sequential acquisitions will still load,
  but channels may come back with unknown (NaN) emission/excitation.

## Quick start

```matlab
main_run_pipeline
```

This will:

1. Check Bio-Formats is set up correctly.
2. Open a settings GUI (target feature size, circularity limits, Cellpose
   parameters, ROI crop padding).
3. Ask you to select one or more `.lif` files directly (multi-select file
   dialog) and an output folder for combined results.
4. Scan every selected `.lif` file, list every FOV/series inside them, and
   let you tick which ones to process (all or a subset) in a checkbox
   table.
5. Run the **consistency check** across all selected series (see above). If
   it fails, you'll get a report of exactly which file/channel disagrees
   with the reference, and the run stops before touching Cellpose.
6. Ask you to identify the brightfield frame and fluorescence frame(s) used
   for segmentation, from a montage of the first selected series (with
   emission/excitation wavelengths shown alongside, read from metadata).
   This assignment is applied to every sample in the batch.
7. Automatically group the remaining (non-BF) channels by excitation
   wavelength and show you the proposed grouping to review/edit/rename
   before continuing.
8. Run segmentation + spectral extraction over every sample and save
   results next to each `.lif` file (in a `<file>_segmented/segmented_output`
   sub-folder) plus combined spectra workbooks in the chosen output folder.

## File overview

| File | Purpose |
|---|---|
| `main_run_pipeline.m` | Top-level orchestration script. |
| `gui_pipelineSettings.m` | Launch-time settings GUI (feature size, circularity, Cellpose, padding); returns a `cfg` struct. |
| `gui_selectSeries.m` | Checkbox table to pick which `.lif` FOVs/series to process. |
| `utils_checkSeriesConsistency.m` | Verifies all selected series share the same channel count and per-channel emission/excitation layout before processing starts. |
| `gui_selectChannelRoles.m` | Montage + table to assign BF/fluorescence roles to frames (shows metadata wavelengths when known). |
| `spectra_autoGroupByExcitation.m` | Automatically clusters non-BF channels into spectral groups by their active excitation wavelength(s). |
| `gui_selectSpectralGroups.m` | Review/edit dialog for the auto-proposed spectral channel groups before processing. |
| `utils_checkBioformats.m` | Verifies the Bio-Formats toolbox/jar are available; gives setup instructions if not. |
| `utils_findLIFFiles.m` | Recursively find `.lif` files (used internally; main script now also supports direct multi-file selection). |
| `utils_readLIFSeriesList.m` | Enumerate FOVs/series in a `.lif` file and recover per-channel pixel size, emission range/midpoint, excitation wavelength(s), and brightfield flag, by parsing the embedded Leica sequential-scan XML directly. |
| `utils_dumpLIFMetadata.m` | Diagnostic: dump a `.lif` file's raw Bio-Formats metadata (global + per-series + OME channel info) to console/CSV, for troubleshooting new acquisition setups. |
| `utils_readLIFSeries.m` | Load the full channel stack + metadata for one `.lif` series in one call (convenience; not used by the main loop, which reads frame-by-frame). |
| `utils_readFrames.m` | Frame/channel reader; dispatches to the correct `.lif` series. |
| `utils_parseSampleTag.m` | Generic helper to derive a safe file-name tag from a folder/sample name. |
| `seg_runCellposeModel.m` | Run Cellpose 3 on a 2-channel image via the MATLAB Python bridge (with optional tiling for large images, and a robust NumPy→MATLAB mask conversion with fallback). |
| `seg_stitchTiles.m` | Stitch tiled Cellpose outputs back into one image/mask, merging labels across tile seams. |
| `seg_refineMask.m` | Border-clearing + circularity/size filtering + relabeling of the Cellpose mask. |
| `spectra_extractROISpectra.m` | Extract normalized per-ROI spectra for each configured spectral channel group. |
| `spectra_computePhasor.m` | Compute spectral phasor coordinates (G, S) from wavelength/intensity data. |
| `spectra_drawPhasorAxes.m` | Draw the reference phasor polar/wavelength axes. |
| `spectra_defaultChannelConfig.m` | Fallback default spectral channel group definitions (used only if metadata-based auto-grouping is unavailable). |
| `dimred_runUMAP.m` | Optional: run UMAP on any exported feature matrix via Python's `umap-learn`. |

### Legacy / unused files

`gui_selectInputMode.m`, `utils_findImageFolders.m`, `utils_readMetadataXML.m`
and `utils_collateChannels.m` were part of an earlier TIFF-folder input mode
that has since been fully replaced by direct `.lif` reading. They are no
longer called anywhere in the pipeline and can be deleted; they are kept
in this snapshot only for reference.

## How emission and excitation are determined

Leica LAS X sequential-scan acquisitions store one `ATLConfocalSettingDefinition`
block per sequence (`Seq. 1`, `Seq. 2`, ...) inside the `.lif` file's
embedded metadata XML. For each sequence block, the pipeline:

1. Reads the `DetectorList` — each `Detector` (e.g. `PMT 1`, `HyD 2`,
   `HyD 4`, `HyD 5`, `PMT Trans`) has an `IsActive` flag and a `Channel`
   number.
2. For detectors with a matching `Spectro/MultiBand` entry (same `Channel`
   number), **emission** = that band's `[TargetWaveLengthBegin,
   TargetWaveLengthEnd]` (stored as `emissionAll`), and the midpoint
   (stored as `emission_nm`). Detectors with no spectral band (e.g.
   `PMT Trans`) are flagged as brightfield/transmission, with emission = NaN.
3. Reads the `ShutterList` to see which light source group (UV / Visible)
   is open for that sequence, then within an open group, the `AotfList`
   laser line(s) with non-zero `IntensityDev` are the **active
   excitation wavelength(s)** for that sequence (`excitation_nm` for the
   primary value, `excitationAll` for the complete set, since more than one
   line can be active at once).

This recovers the same per-channel information LAS X's own human-readable
acquisition report shows, directly from the file, with no manual export
step and no species/dye assumptions. See `utils_dumpLIFMetadata.m` if you
need to debug a new/different acquisition protocol.

## Output, per processed series

Inside `<file>_segmented/segmented_output/`:

- `<name>_mask.tif` — full label mask (0 = background, 1..N = ROIs).
- `<name>_overlay.png` — BF/FL segmentation overlay figure.
- `<name>_metadata.csv` — per-ROI shape properties (diameter, axes, circularity).
- `<name>_crop_<k>.tif` and `<name>_mask_<k>.tif` — per-ROI bounding-box crops (BF+FL) and mask.
- `<name>_fluoSummary.png` — segmentation + spectra + phasor summary figure.
- `<name>_fluoData.xlsx` — one sheet per spectral group with per-ROI spectra.
- `<name>_pipelineVars.mat` — key workspace variables for that sample.

A copy of each `_fluoData.xlsx` is also written into the combined output
folder you chose at launch, prefixed with a tag derived from the sample name.

## Notes / assumptions

- Target feature diameter, circularity limits and diameter margin are
  single global values for the whole batch (set in the GUI) — there is no
  per-sample species/dye lookup table in this release.
- The consistency check (step 5 above) is deliberately strict: if it fails,
  fix or re-acquire the offending file(s), or re-select a consistent subset
  of series, rather than trying to force mixed layouts through the batch.
- Spectral channel groups are auto-proposed from metadata but always
  reviewable/editable before processing; `spectra_defaultChannelConfig.m`
  is only a fallback for when metadata-based grouping cannot be used.
