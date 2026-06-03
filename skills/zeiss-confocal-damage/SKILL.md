---
name: zeiss-confocal-damage
description: Process ZEISS confocal microscopy folders containing .lsm images for JC-1 and AO damage probes. Use when the user says they need to process JC-1/AO data, or when Codex needs to analyze ZEISS/ZEN LSM image folders, compute channel ratio metrics such as channel 2 divided by channel 1, select representative Dark/Light images by ratio, and generate publication-style 488nm/532nm/Merge panels plus CSV summaries for NBS-Cu/NBS cell damage experiments.
---

# ZEISS Confocal Damage

Use this skill for ZEISS/ZEN `.lsm` confocal microscopy workflows, especially folders organized like:

```text
root/
  NBS-Cu/
    Dark/JC-1/*.lsm
    Light/JC-1/*.lsm
    Dark/AO/*.lsm
    Light/AO/*.lsm
  NBS-6C/
    Dark/JC-1/*.lsm
    Light/JC-1/*.lsm
    Dark/AO/*.lsm
    Light/AO/*.lsm
```

## Experiment Rules

- Treat `NBS-Cu` and `NBS-6C` as compounds.
- Display `NBS-6C` as `NBS` in final figures.
- Treat `JC-1` as the mitochondrial damage probe.
- Treat `AO` as the lysosomal damage probe.
- Render channel 1 as green and title it `488nm`.
- Render channel 2 as red and title it `532nm`.
- Compute the damage-selection ratio as `channel2_mean / channel1_mean`.
- Treat smaller ratio values as higher damage.
- If a terminal probe folder has two `.lsm` files:
  - For `Dark`, choose the image with the highest ratio.
  - For `Light`, choose the image with the lowest ratio.
- If a terminal probe folder has one `.lsm` file, choose that image.

## Workflow

1. Confirm the input root folder and output folder.
2. Run `scripts/process_zeiss_lsm.py` on the input root to compute ratios and create channel tiles.
3. Run `scripts/render_zeiss_panels.ps1` on the same output folder to create final panels.
4. Inspect the generated PNG panels before responding.
5. Return links to:
   - selected-ratio CSV
   - all-candidate CSV
   - `JC-1` panel PNG
   - `AO` panel PNG

Example command:

```powershell
python C:\Users\Administrator\.codex\skills\zeiss-confocal-damage\scripts\process_zeiss_lsm.py `
  "D:\downloads\20260601" `
  "C:\Users\Administrator\Documents\Codex\2026-06-03\zen-skill-mcp\outputs"

powershell -NoProfile -ExecutionPolicy Bypass `
  -File C:\Users\Administrator\.codex\skills\zeiss-confocal-damage\scripts\render_zeiss_panels.ps1 `
  -OutputDir "C:\Users\Administrator\Documents\Codex\2026-06-03\zen-skill-mcp\outputs" `
  -Prefix "zeiss"
```

If `python` is not on `PATH`, use the installed interpreter path directly.

## Output Conventions

Default output filenames:

- `zeiss_selected_ratios.csv`
- `zeiss_all_candidate_ratios.csv`
- `zeiss_JC-1_selected_panels.png`
- `zeiss_AO_selected_panels.png`
- `selected_tiles/*.bmp`

Final figure layout:

```text
compound | probe + vertical line | Dark/Light | 488nm | 532nm | Merge
```

Use Arial throughout. Keep top column headings and `Dark`/`Light` labels the same size. Keep the probe label and short vertical line close to the `Dark`/`Light` column, with the line covering only the Dark/Light label height range.
