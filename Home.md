# Dataset

End‑to‑end tooling for real (SEAME) and synthetic (CARLA) data sources, allow the creation and maintenance of well defined datasets for the Downstream Neural Network training on our models.

---

## Documentation Pages

Wiki Links containing all the tools detailed information:
- [**CARLA Extraction**](https://github.com/SEAME-pt/Team02-Dataset/wiki/CARLA) – Simulator capture & setup
- [**Frame Extraction**](https://github.com/SEAME-pt/Team02-Dataset/wiki/Frame-Extraction) – From Video to distinct frames (extraction)
- [**Annotation Tools**](https://github.com/SEAME-pt/Team02-Dataset/wiki/Annotation%E2%80%90Tools) – Lanes, polygons, areas , objects annotations.
- [**Traffic Signs**](https://github.com/SEAME-pt/Team02-Dataset/wiki/Traffic%E2%80%90Signs) – Cropping and annotation for traffic signs
___

## Tools Table

| Script | Purpose |
|------|---------|
| `SEAME/extract_frames.py` | Extract and save distinct frames from videos |
| `SEAME/lane_annotations.py` | Create polyline annotations for multiple lanes|
| `SEAME/obstacle_anotations.py` | Create drivable areas and objects polygons annotations |
| `SEAME/signals_cutter.py` | ROI crop + class annotation |
| `Carla/lane_annotations.py` | Create annotations for lanes |
| `Carla/object_annotations.py -c 5` | RGB + semantic masks data extraction |

___

## Technical Highlights

- Frame extraction with SSIM similarity filtering + optional frame skipping
- Lane annotation (raw polylines → TuSimple‑styled )
- Polygon annotation: drivable_area, car, sign, lights (multi‑polygons per class)
- Sign/light ROI crop tool with class‑folder output + metadata JSON
- Synthetic CARLA capture: paired RGB + semantic ID masks
- Standard outputs: lane JSONL, polygon JSONL, semantic masks, crop folders
- PyTorch loaders: lane (binary mask) & road (multi-class mask)
- Unified class IDs: 0 background, 1 drivable_area, 2 car, 3 lights, 4 sign ...
- Incremental JSONL editing

>Instructions at **[Documentation Pages](https://github.com/SEAME-pt/Team02-Dataset/wiki#documentation-pages)**

---

## Repo Structure
```bash
Dataset
├── Carla
│   ├── lane_annotations.py        # Lane annotation on CARLA frames
│   ├── object_annotations.py      # Auto capture (RGB + semantic masks)
│   └── requirements.txt
│
├── SEAME
│   ├── extract_frames.py          # Frame extraction (SSIM filtering)
│   ├── lane_annotations.py        # Lane polyline annotation (JSONL)
│   ├── obstacle_anotations.py     # Multi-class polygon annotation
│   ├── signals_cutter.py          # Sign/light ROI crop & metadata
│   ├── SEAMELaneDataset.py        # Lane dataset (mask generation)
│   ├── SEAMERoadDataset.py        # Road/object segmentation dataset
│   ├── lane_annotations.json      # Saved lane annotations (JSONL)
│   ├── obstacle_annotations.json  # Saved polygon annotations (JSONL)
│   ├── frames/                    # Extracted frames
│   ├── assets/                    # Raw video recordings
│   └── SEAMEsignals/              # Cropped sign/light images + metadata
│
└── README.md
```

---
> For more details see [Documentation Pages](https://github.com/SEAME-pt/Team02-Dataset/wiki#documentation-pages) wiki pages.