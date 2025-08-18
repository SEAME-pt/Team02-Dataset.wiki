
**Annotations Pipeline**

End‑to‑end manual annotation tooling for creating lanes, drivable area / object polygons, traffic signs/lights crops across real (SEAME) and synthetic (CARLA) data.

---

# Overview

- Frames already generated in previous steps.
- Lane Annotation with poly lines.
- Polygon Annotation (drivable area, cars, lights, signs and unknown).
- Traffic Sign / Light Cropping and classification dataset.
- Option to Reopen and edit any stage (JSONL & metadata, incremental and overwrite-safe).

---

## Lane Annotation Tool

**Tool:** `SEAME/lane_annotations.py` (same logic: `Carla/lane_annotations.py`)  
**Purpose:** Capture lane centerlines as polylines and store them in jsonl format.

### Process
- Input: Directory of frame images .
- Displays each frame in an OpenCV window.
- User clicks sequential points along a lane.
- Key commands shown on the terminal.
- Ability to draw the lane or multiple lanes and keep saving and working on the next frame.
- JSONL record is appended (or rewritten) for each frame ensuring re-edit:
- On reopen, script loads existing JSONL and allows modifications.

### Output
- `lane_annotations.json`.
- Persistent editing: re-running on same folder updates existing entry.

### Key Features
- Consistent vertical sampling ensures uniform tensor masks later.
- Original raw clicks retained for better future re-fitting or modeling.
- Works identically for real (SEAME) and synthetic (CARLA) imagery.

### Usage
1. Ensure `frames/` populated.
2. Run script in repo root (adjust relative paths if needed).
3. Annotate each frame; skip unlabeled frames if desired (they simply won’t appear in JSONL).
4. Re-run any time to adjust lanes.

---

## Obstacle & Drivable Area Polygon Annotation

**Tool:** `SEAME/obstacle_anotations.py`  
**Purpose:** Draw multi-class polygons (semantic regions / instances) over frames for segmentation tasks.

### Process
- Input: `frames/` images + existing `obstacle_annotations.json` (optional).
- Opens each frame in an OpenCV window.
- User draws polygon.
- Class cycling allows to choose which class each polygon drawn is tagged to.
- Polygons for the current class are rendered with distinct color overlays.
- Editing options and usable keys are shown in the terminal:
- Upon saving or moving to next frame, JSONL line is created/updated:
- Each class represented once with an array of polygons (0..N polygons).

### Output
- `obstacle_annotations.json` (JSONL).
- Each frame’s semantic structure (multi-class polygons).
- Ready for rasterization (mask generation) by `SEAMERoadDataset.py`.

### Key Features
- Multi-class support in one pass per frame.
- Incremental editing (existing polygons loaded when revisiting).
- Separate from lane tool to reduce cognitive load.

### Usage
- Confirm frames exist.
- Run script; annotate drivable area first (broad region), then objects/obstacles.
- Keep polygons simple (fewer points) unless high precision required.
- Reopen to refine boundaries as needed.
---

# 4. Synthetic (CARLA) Lane Annotation (Optional)

**Tool:** `Carla/lane_annotations.py`  
**Purpose:** Same as real lane tool, applied on synthetic frames to align formats (domain adaptation / mixed training).

### Differences
- Source frames often already uniformly spaced and visually clean.
- Use identical process & JSONL schema for domain unification.

---

# 5. Integration With Dataset Loaders

(Consumption—not manual annotation—but shows why formats matter.)

- `SEAMELaneDataset.py`:
  - Reads lane JSONL, reconstructs sampled X coordinates vs `h_samples`, rasterizes to binary mask.
- `SEAMERoadDataset.py`:
  - Reads polygon JSONL, fills per-class masks (0–4) into a single semantic mask.
- Sign crops:
  - Used separately (classification dataset) or future integration (not currently auto-loaded here).

--

## Quick Summary

- Lanes: `python SEAME/lane_annotations.py`
- Lanes(CARLA): `python Carla/lane_annotations.py`
- Polygons objects/obstacles: `python SEAME/obstacle_anotations.py`
- Traffic Signs/Lights: `python SEAME/signals_cutter.py`