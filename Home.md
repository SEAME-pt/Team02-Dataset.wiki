# Dataset

Data preparation layer for perception research.
End‑to‑end dataset tooling for real (SEAME) and synthetic (CARLA) sources, filters video frames, enables manual lane, drivable area/object and traffic sign/light annotation, generates CARLA RGB plus semantic masks, and standardizes outputs (JSONL, masks, class‑organized crops) for downstream perception model training.
Delivers standardized annotations and masks.

---

## Documentation Pages
- [CARLA-Extraction](https://github.com/SEAME-pt/Team02-Dataset/wiki/CARLA)                    - **data extraction and instructions**
- [Frame-Extraction](https://github.com/SEAME-pt/Team02-Dataset/wiki/Frame-Extraction)         - **Frame extraction overview**
- [Annotation-Tools](https://github.com/SEAME-pt/Team02-Dataset/wiki/Annotation%E2%80%90Tools)  - **Annotation generation**
- [Traffic-Signs](https://github.com/SEAME-pt/Team02-Dataset/wiki/Traffic%E2%80%90Signs)        - **Traffic signs and lights, cropping and an notations**.
- [Data Treatment](https://github.com/SEAME-pt/Team02-Dataset/wiki/Data-Treatment)              - **work in progress please take a look**

---

## Technical Highlights

# Apagar este abaixo(Technical Highlights):

- Data Sources:
  - SEAME: Recorded lab driving video → filtered frames.
  - CARLA: Automated simulator capture (RGB + semantic masks).
- Frame Extraction from videos
- Frame Reduction:
  - SSIM-based similarity filtering + configurable temporal skipping.
- Annotation Tooling:
  - Lane centerline polylines.
  - Multi-class polygons: drivable_area, car, sign, lights.
  - Traffic sign / light ROI cropping with per-class folder structure + metadata.
- Standardized Outputs:
  - JSONL lane annotations.
  - JSONL polygon annotations.
  - Semantic masks.
  - Sign/light crops + crop_metadata.json.
- Dataset Loaders:
  - `SEAMELaneDataset.py`: Rasterizes lane polylines to binary mask tensors.
  - `SEAMERoadDataset.py`: Rasterizes polygons to multi-class mask
- Augmentation:
  - Albumentations pipeline for segmentation; external augmentation hook for lanes.
- Re-edit Support:
  - JSONL retains original clicked coordinates for iterative refinement.
- Separation of Concerns:
  - No training/inference logic—pure data curation and standardized access layer.

# Ou Apagar este abaixo (Technical Highlights):

- **Frame Extraction from videos**
  - Frame similarity filtering. 
  - Configurable frame skipping.
  - Outputs images with configurable sequential IDs. 

- **Lane Annotations**  
  - Interactive lane annotation polyline tool, JSONL format.

- **Obstacle & Object Annotation tools** 
  - Labeling and Annotation of multiple zones.   
  - Multi-class Support: `drivable_area, car, sign, lights`.  
  - Polygon overlay rendering with JSONL export.  

- **Cropping Tool for Traffic Signs**  
  - Manual fast ROI selection.
  - Class assignment and output file stored.  

- **Synthetic Capture (Carla/object_annotations.py)**
  - Automated CARLA pipeline for paired RGB + semantic masks.  
  - Ego + traffic spawning, autopilot, randomization.  
  - Synchronous tick mode for frame alignment.  
  - Outputs into `obj_dataset/images/` and `obj_dataset/masks/`.  

- **Dataset Loaders**
  - Binary lane mask synthesis, PyTorch compatible.  
  - Multi-class segmentation masks via Augmentations transforms.  
  - Support for augmentation, resizing, normalization, and tensor output.  

- **Common Features**
  - Shared segmentation taxonomy (`0 background, 1 drivable_area, 2 car, 3 lights, 4 sign`).  
  - JSONL design for incremental append/edit.  
  - Augmentation hooks: Albumentations (road segmentation) + external lane augmentation.  

---

## Repo Structure

```bash
Dataset
├── Carla                          # Tools Specific for CARLA
│   ├── lane_annotations.py        # lane annotation for CARLA rendered images.
│   ├── object_annotations.py      # Automated capture script for RGB images + semantic masks.
│   └── requirements.txt           
│
├── SEAME                          # Tools for Laboratory Data treatment.
│   ├── extract_frames.py          # Frame extractor from drive recordings.
│   ├── lane_annotations.py        # Lane annotation (JSONL format)
│   ├── obstacle_anotations.py     # Annotation Tool ofr Objects and Obstacles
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

For detailed usage and workflows, see the linked wiki pages in this [section](https://github.com/SEAME-pt/Team02-Dataset/wiki#documentation-pages).
