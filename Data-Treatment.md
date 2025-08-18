# porque isto aparece qual a importancia ?

___

- [Data-Formats]() – TuSimple lane JSONL, multi-class polygon JSONL, sign crops, CARLA masks
- [Dataset-Loaders]() – PyTorch loader APIs, tensor shapes, augmentations  
- [Synthetic-Capture] Deixar com o Jorge para colocar na pagina principal da wiki do dataset ??

___



## Don't Delete yet:


## Technical Highlights

- **Frame Extraction (SEAME/extract_frames.py)**
  - Frame similarity filtering. 
  - Configurable frame skipping.
  - Outputs images with configurable sequential IDs. 

- **Lane Annotation (SEAME/lane_annotations.py, Carla/lane_annotations.py)**  
  - Interactive lane annotation polyline tool, JSONL format.  
  - 50 fixed vertical samples (`h_samples`).  
  - JSONL incremental saving and re-edit support. 

- **Obstacle & Object Annotation (SEAME/obstacle_anotations.py)** 
  - Labeling and Annotation of multiple zones.   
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
