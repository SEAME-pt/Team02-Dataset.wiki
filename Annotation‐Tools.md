**Annotations Pipeline (SEAME)**

Manual tools to label lane labeling and area/object polygons on real images.
- Lane lines → stored as raw polyline point lists in JSONL.
- Area & object polygons (drivable_area, car, sign, lights).
- Open, edit, and re‑save any frame.

___
**Scripts**
- Lanes: `python SEAME/lane_annotations.py`
- Polygons: `python SEAME/obstacle_anotations.py`

---
# Lane Annotations
**Purpose:** Mark each lane line and store raw clicked points (no in‑script resampling).

## Process
- Input folder: `SEAME/frames/`
- Shows one image at a time (OpenCV window).
- Click points in order along a lane; finalize to begin another lane.
- Multiple lanes per frame supported.
- On reopen, existing lane points for that frame are loaded and can be edited.
- The script does NOT: generate TuSimple `h_samples`, interpolate, or rasterize masks (those happen later in dataset code if needed).

**Output**
- `SEAME/lane_annotations.json` (JSON Lines; each line includes `raw_file` and a list of lanes, each lane = list of `[x,y]` points).

**Key Features**
- Ease of use.
- Pure polyline storage (raw geometry).
- Skip a frame to leave it unlabeled (no line written).

**Usage**
- Ensure images are in `SEAME/frames/`.
- Run the script, click lane points, finalize, move to next frame.
- Re-run anytime to adjust existing lane polylines.
- [Keyboard Controls](https://github.com/SEAME-pt/Team02-Dataset/wiki/Usage-Controls)) More information here.

---

# Obstacle / Drivable Area Annotation
**Purpose:** Draw multi‑class polygons (semantic regions) for later mask generation.

## Process
- Uses frames plus (optional) existing `SEAME/obstacle_annotations.json`.
- Displays current frame and previously saved polygons (if any).
- Cycle active class (shown in terminal).
- Click vertices; finalize to close polygon.
- Add more polygons or switch class; save / next updates the frame’s JSONL line.

**Output**
- `SEAME/obstacle_annotations.json` (JSON Lines; one object per annotated frame with per‑class polygon lists).

**Key Features**
- Classes: drivable_area, car, sign, lights.
- Multiple polygons per class.
- Existing polygons reload for edits.

**Usage**
- Confirm frames exist.
- Typically label drivable_area first, then cars / signs / lights.
- Keep vertex count minimal while preserving shape.
- Reopen to refine.
- [Keyboard Controls](https://github.com/SEAME-pt/Team02-Dataset/wiki/Usage-Controls)) More information here.

---
**Integration With Dataset Loaders**
- `SEAMELaneDataset.py`: reads raw lane polylines from `lane_annotations.json`, then (inside the dataset code) performs any needed sampling/rasterization to produce a binary lane mask.
- `SEAMERoadDataset.py`: reads `obstacle_annotations.json`, rasterizes polygons into a multi-class mask (IDs: 0 background, 1 drivable_area, 2 car, 3