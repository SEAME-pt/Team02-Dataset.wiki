# Dataset

Data preparation layer for perception research.  
End‑to‑end tooling for real (SEAME) and synthetic (CARLA) sources: frame filtering, manual lane + drivable area / object / sign / light annotation, traffic sign & light cropping, synthetic RGB + semantic mask capture, and standardized outputs (JSONL, masks, class‑organized crops) for downstream model training.

---

## Documentation Pages
- [CARLA Extraction](https://github.com/SEAME-pt/Team02-Dataset/wiki/CARLA) – Simulator capture & setup
- [Frame Extraction](https://github.com/SEAME-pt/Team02-Dataset/wiki/Frame-Extraction) – Video → distinct frames
- [Annotation Tools](https://github.com/SEAME-pt/Team02-Dataset/wiki/Annotation%E2%80%90Tools) – Lanes & polygons
- [Traffic Signs](https://github.com/SEAME-pt/Team02-Dataset/wiki/Traffic%E2%80%90Signs) – Cropping & metadata
- [Data Treatment](https://github.com/SEAME-pt/Team02-Dataset/wiki/Data-Treatment) – (WIP) loaders & formats

---

## Technical Highlights
- Frame extraction with SSIM similarity filtering + optional frame skipping
- Lane annotation (raw polylines → TuSimple‑style sampled later in loaders)
- Polygon annotation: drivable_area, car, sign, lights (multi‑polygons per class)
- Sign/light ROI crop tool with class‑folder output + metadata JSON
- Synthetic CARLA capture: paired RGB + semantic ID masks
- Standard outputs: lane JSONL, polygon JSONL, semantic masks, crop folders
- PyTorch loaders: lane (binary mask) & road (multi-class mask)
- Unified class IDs: 0 background, 1 drivable_area, 2 car, 3 lights, 4 sign
- Incremental JSONL editing (reopen & update per frame)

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

### Core Scripts Resume 
| Script | Command Example | Purpose |
|--------|-----------------|---------|
| Frame Extraction | `python SEAME/extract_frames.py` | Save distinct frames |
| Lane Annotation (SEAME) | `python SEAME/lane_annotations.py` | Click lane polylines |
| Polygon Annotation (SEAME) | `python SEAME/obstacle_anotations.py` | Draw drivable/objects polygons |
| Sign/Light Cropper | `python SEAME/signals_cutter.py` | ROI crop + class folders |
| Lane Annotation (CARLA frames) | `python Carla/lane_annotations.py` | Same as SEAME lanes |
| Synthetic Capture (CARLA) | `python Carla/object_annotations.py -c 5` | RGB + semantic masks |


For detailed workflows use the wiki links.