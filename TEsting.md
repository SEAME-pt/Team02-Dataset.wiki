# Dataset Tooling Module (SEAME & CARLA)

The Dataset module provides the data preparation layer for perception research.  
It integrates real-world collection (SEAME Lab) and synthetic generation (CARLA) into a unified pipeline, supporting annotation, dataset formatting, and PyTorch loaders for training.  
This repo is a submodule of the perception tooling stack.  

---

## Documentation Pages

- [Overview](../README.md) – High-level purpose & quick starts  
- [Annotation-Tools](Annotation-Tools) – Lane, polygon, and signals cutter UX & controls  
- [Data-Formats](Data-Formats) – TuSimple lane JSONL, multi-class polygon JSONL, sign crops, CARLA masks  
- [Dataset-Loaders](Dataset-Loaders) – PyTorch loader APIs, tensor shapes, augmentations  
- [Synthetic-Capture](Synthetic-Capture) – CARLA automation workflow & parameters  
- [Frame-Extraction](Frame-Extraction) – Similarity filtering logic & best practices  
- [Traffic-Signs](Traffic-Signs) – Class taxonomy & crop metadata schema  
- [Roadmap](Roadmap) – Planned enhancements (COCO export, auto-suggested crops, unified CLI)  

---

## Technical Highlights

- Modalities:  
  - Real frames extracted from camera video  
  - Manual lane centerlines (TuSimple JSONL)  
  - Manual polygons for road, cars, signs, and lights  
  - Cropped traffic sign/light exemplars  
  - Synthetic RGB + semantic masks from CARLA  

- Core Scripts:  
  - `SEAME/extract_frames.py` – SSIM-based frame filtering  
  - `SEAME/lane_annotations.py` – Ordered-point lane annotation  
  - `SEAME/obstacle_anotations.py` – Multi-class polygon tool  
  - `SEAME/signals_cutter.py` – ROI cropper & class organizer  
  - `Carla/object_annotations.py` – Automated RGB + semantic capture  
  - `Carla/lane_annotations.py` – Manual lane labeling on CARLA frames  
  - `SEAMELaneDataset.py` / `SEAMERoadDataset.py` – PyTorch loaders  

- File Formats:  
  - JSONL (lanes, polygons)  
  - Semantic masks (CARLA, class IDs)  
  - Sign crops in class-folder hierarchy with metadata  

- Augmentation:  
  - Lanes: external augmentation module (`src.augmentation.LaneDetectionAugmentation`)  
  - Road segmentation: Albumentations (resize, flip, scale, rotate, brightness/contrast, normalize)  

- Class Maps (Segmentation):  
  - `0 background, 1 drivable_area, 2 car, 3 lights, 4 sign`  

---

## Repo Structure (summary)

```bash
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
