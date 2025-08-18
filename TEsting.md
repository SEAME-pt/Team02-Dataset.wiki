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

---

## Technical Highlights

- **Frame Extraction (SEAME/extract_frames.py)**  
  - SSIM-based similarity filtering with `similarity_threshold`.  
  - Configurable `skip_frames` for temporal downsampling.  
  - Outputs sequentially named `.jpg` frames.  

- **Lane Annotation (SEAME/lane_annotations.py, Carla/lane_annotations.py)**  
  - Interactive lane polyline tool → TuSimple JSONL format.  
  - 50 fixed vertical samples (`h_samples`).  
  - JSONL incremental saving and re-edit support.  

- **Polygon Annotation (SEAME/obstacle_anotations.py)**  
  - Multi-class labeling: `drivable_area, car, sign, lights`.  
  - Polygon overlay rendering with JSONL export.  
  - Incremental editing per frame.  

- **Traffic Sign Cropping (SEAME/signals_cutter.py)**  
  - Manual ROI crops with numeric class assignment.  
  - Organized into `SEAMEsignals/<class>/...`.  
  - Metadata JSON with source frame + coordinates.  

- **Synthetic Capture (Carla/object_annotations.py)**  
  - Automated CARLA pipeline for paired RGB + semantic masks.  
  - Ego + traffic spawning, autopilot, randomization.  
  - Synchronous tick mode for frame alignment.  
  - Outputs into `obj_dataset/images/` and `obj_dataset/masks/`.  

- **Dataset Loaders**  
  - `SEAMELaneDataset.py` – Binary lane mask synthesis, PyTorch compatible.  
  - `SEAMERoadDataset.py` – Multi-class segmentation masks via Albumentations transforms.  
  - Both support augmentation, resizing, normalization, and tensor output.  

- **Common Features**  
  - Unified TuSimple lane format across real and synthetic.  
  - Shared segmentation taxonomy (`0 background, 1 drivable_area, 2 car, 3 lights, 4 sign`).  
  - JSONL design for incremental append/edit.  
  - Augmentation hooks: Albumentations (road segmentation) + external lane augmentation.  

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
│   ├── lane_annotations.json      # (Generated) Lane JSONL file
│   ├── obstacle_annotations.json  # (Generated) Polygon JSONL file
│   ├── frames/                    # Extracted frames
│   └── SEAMEsignals/              # Cropped traffic sign dataset
│
└── README.md
```

---

Check this link for more information:

