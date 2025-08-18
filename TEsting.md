# Dataset Tooling Module (SEAME & CARLA)


This repository represents our data preparation layer intended to feed and improve higher-level perception & training.
Provides the end‑to‑end pipeline for creating both real-world (SEAME LAB) and synthetic (CARLA) perception datasets.
Includes 
---

## Documentation Pages

Create the following wiki pages (or map to existing ones):

- [Overview](../README.md) – High-level purpose & quick starts
- [Annotation-Tools](Annotation-Tools) – Lane, polygon, and signals cutter UX & controls
- [Data-Formats](Data-Formats) – TuSimple lane JSONL, multi-class polygon JSONL, sign crops, CARLA masks
- [Dataset-Loaders](Dataset-Loaders) – PyTorch loader APIs, tensor shapes, augmentations
- [Synthetic-Capture](Synthetic-Capture) – CARLA automation workflow & parameters
- [Frame-Extraction](Frame-Extraction) – Similarity filtering logic & best practices
- [Traffic-Signs](Traffic-Signs) – Class taxonomy & crop metadata schema
- [Roadmap](Roadmap) – Planned enhancements (COCO export, auto-suggested crops, unified CLI)

(Adjust page names if using GitHub wiki; spaces become dashes automatically.)

---

## Technical Highlights

- Modalities Supported:
  - Real frames (camera video -> filtered frames)
  - Manual lane centerlines (TuSimple format)
  - Manual multi-class polygons (road, car, sign, lights)
  - Cropped traffic sign / light exemplars
  - Synthetic RGB + semantic segmentation (CARLA)
- Core Scripts:
  - `SEAME/extract_frames.py` – SSIM-based uniqueness filtering
  - `SEAME/lane_annotations.py` – Ordered point lane tool (interpolated sampling)
  - `SEAME/obstacle_anotations.py` – Multi-class polygon annotation
  - `SEAME/signals_cutter.py` – ROI cropper & class folder organizer
  - `Carla/object_annotations.py` – Automated ego + sensors + traffic capture
  - `Carla/lane_annotations.py` – Lane labeling on Carla PNG frames
  - `SEAMELaneDataset.py` / `SEAMERoadDataset.py` – PyTorch datasets
- File Formats:
  - JSON Lines (one object per line) for lanes & polygons
  - Semantic masks: single-channel PNG (CARLA class IDs)
  - Sign crops: class-indexed directory tree + `crop_metadata.json`
- Augmentation:
  - Lane dataset references external `src.augmentation.LaneDetectionAugmentation`
  - Road segmentation uses Albumentations (resize, flip, shift/scale/rotate, brightness/contrast, normalize)
- Class Maps (Segmentation): `0 background, 1 drivable_area, 2 car, 3 lights, 4 sign`
- Reproducibility:
  - JSONL allows incremental append; scripts overwrite via full rewrite on save
  - Deterministic interpolation count (50 h_samples) for lanes

---

## Submodule Integration Points

| Consumer | Uses | Notes |
|----------|------|-------|
| Perception Training Repo | Dataset loaders | Expects consistent JSONL schemas & image resizing dims |
| Model Zoo / Experiments | Augmentations + loaders | Add config-driven transforms as needed |
| Jetson Runtime (future) | Traffic sign classifier training data | `SEAMEsignals` crops feed classifier training |
| Simulation QA | Synthetic masks | Enables domain gap studies (real vs synthetic) |

---

## Typical Pipelines

### Real (SEAME)
1. Record video -> place in `SEAME/assets/`
2. Run `extract_frames.py` (tune `similarity_threshold`, `skip_frames`)
3. Annotate lanes (`lane_annotations.py`) – ensure each lane added (A) before finalizing (F)
4. Annotate polygons (`obstacle_anotations.py`) – cycle classes with `T`
5. Crop traffic signs (`signals_cutter.py`) – build classifier dataset
6. Train models with `SEAMELaneDataset` / `SEAMESegmentationDataset`

### Synthetic (CARLA)
1. Launch CARLA server
2. Execute `object_annotations.py` – collects `obj_dataset/images` + `obj_dataset/masks`
3. (Optional) Export frames to manual lane tool (`Carla/lane_annotations.py`)
4. Merge or compare synthetic vs real via unified training code

---

## Data Artifacts Summary

| Artifact | Location | Producer | Consumer |
|----------|----------|----------|----------|
| Frames | `SEAME/frames/*.jpg` | `extract_frames.py` | All annotation tools |
| Lane JSONL | `SEAME/lane_annotations.json` | Lane tool | Lane dataset loader |
| Polygon JSONL | `SEAME/obstacle_annotations.json` | Polygon tool | Segmentation loader |
| Sign Crops | `SEAME/SEAMEsignals/*` | Signals cutter | Sign/light classifier |
| Crop Metadata | `SEAME/SEAMEsignals/crop_metadata.json` | Signals cutter | Auditing / training stats |
| Synthetic RGB | `Carla/obj_dataset/images/*.png` | CARLA capture | Domain gap experiments |
| Synthetic Masks | `Carla/obj_dataset/masks/*.png` | CARLA capture | Segmentation training |

---

## Key Parameters & Tuning

| Script | Parameter | Effect | Recommendation |
|--------|-----------|--------|----------------|
| extract_frames | `similarity_threshold` | Higher -> fewer saved | Start 0.90, lower to 0.80 for diversity |
| extract_frames | `skip_frames` | Temporal downsampling | Use 3–5 for long videos |
| lane_annotations | Fixed 50 samples | Vertical resolution of lane model signal | Keep consistent across datasets |
| obstacle_anotations | Class cycle order | Annotation ergonomics | Keep most frequent first (road) |
| signals_cutter | Class taxonomy | Class balance | Consider re‑label of Unknown periodically |
| object_annotations | `capture_frequency` | Dataset temporal density | Increase for more data; ensure storage capacity |
| object_annotations | Camera FOV / rez | Perception field | Match real camera intrinsics when possible |

---


```
Dataset
├── Carla
│   ├── lane_annotations.py        # Manual lane annotation on CARLA-rendered PNG frames
│   ├── object_annotations.py      # Automated CARLA capture (RGB + semantic masks)
│   └── requirements.txt
│
├── SEAME
│   ├── extract_frames.py          # Extract unique frames from raw video(s)
│   ├── lane_annotations.py        # Lane annotation (TuSimple JSONL)
│   ├── obstacle_anotations.py     # Polygon annotation (drivable_area, car, sign, lights)
│   ├── signals_cutter.py          # Traffic sign crop & classification tool
│   ├── SEAMELaneDataset.py        # PyTorch Dataset for lane detection
│   ├── SEAMERoadDataset.py        # PyTorch Dataset for multi-class segmentation
│   ├── lane_annotations.json      # (Generated) Lane JSONL file (TuSimple style)
│   ├── obstacle_annotations.json  # (Generated) Polygon JSONL file (multi-class)
│   ├── frames/                    # Extracted frames
│   └── SEAMEsignals/              # Cropped traffic sign dataset (class folders)
│
└── README.md

```


For detailed usage & command examples see ::::::TO BE DEFINED!:::::
