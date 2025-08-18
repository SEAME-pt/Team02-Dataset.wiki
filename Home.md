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
  - Frame similarity filtering via `similarity_threshold`  
  - Configurable frame skipping  
  - Outputs images with configurable sequential IDs  

- **Lane Annotation (SEAME/lane_annotations.py, Carla/lane_annotations.py)**  
  - Interactive lane annotation polyline tool, JSONL format.  
  - 50 fixed vertical samples (`h_samples`).  
  - JSONL incremental saving and re-edit support. 

- **Obstacle & Object Annotation (SEAME/obstacle_anotations.py)** 
  - Labeling / Annotation of multiple image zones.   
  - Multi-class Support: `drivable_area, car, sign, lights`.  
  - Polygon overlay rendering with JSONL export.  
  - Incremental editing per frame.  

- **Frame Cropping Tool (SEAME/signals_cutter.py)**  
  - Manual fast ROI crops.
  - Numeric class assignment, output file stored.  
  - Organazided at `SEAMEsignals/<class>/...`.  
  - Metadata JSON with source frame + coordinates. 

- **Synthetic Capture (Carla/object_annotations.py)**  💀
  - Automated CARLA pipeline for paired RGB + semantic masks.  
  - Ego + traffic spawning, autopilot, randomization.  
  - Synchronous tick mode for frame alignment.  
  - Outputs into `obj_dataset/images/` and `obj_dataset/masks/`.  

- **Dataset Loaders**  💀
  - `SEAMELaneDataset.py` – Binary lane mask synthesis, PyTorch compatible.  
  - `SEAMERoadDataset.py` – Multi-class segmentation masks via Albumentations transforms.  
  - Both support augmentation, resizing, normalization, and tensor output.  

- **Common Features**   💀
  - Unified TuSimple lane format across real and synthetic.  
  - Shared segmentation taxonomy (`0 background, 1 drivable_area, 2 car, 3 lights, 4 sign`).  
  - JSONL design for incremental append/edit.  
  - Augmentation hooks: Albumentations (road segmentation) + external lane augmentation.  

---

## Repo File Structure Organizartion

```bash
Dataset
├── Carla                          # Tools Specific for CARLA
│   ├── lane_annotations.py        # lane annotation for CARLA rendered images.
│   ├── object_annotations.py      # Automated capture script for RGB images + semantic masks.
│   └── requirements.txt           
│
├── SEAME                          # Tools for Laboratory Data treatment.
│   ├── extract_frames.py          # Frame extractor from drive recordings.
│   ├── lane_annotations.py        # Lane annotation (TuSimple JSONL)
│   ├── obstacle_anotations.py     # Annotation Tool- drivable_area, car, sign, lights
│   ├── signals_cutter.py          # Frame cropping and classification
│   ├── SEAMELaneDataset.py        # PyTorch Dataset for lane detection
│   ├── SEAMERoadDataset.py        # PyTorch Dataset for multi-class segmentation
│   ├── lane_annotations.json      # Lane annotations (saved)
│   ├── obstacle_annotations.json  # Objects/ obstacles annotations (saved
│   ├── frames/                    # Frames and images storage
│   ├── assets/                    # temporary driving recordes storage
│   └── SEAMEsignals/              # Cropped and classified images dataset
│
└── README.md
```

---

For detailed usage and workflows, see the linked wiki pages.
