## Technical Highlights

- **Frame Extraction (SEAME/extract_frames.py)**
  - Frame similarity filtering. 
  - Configurable frame skipping.
  - Outputs images with configurable sequential IDs. 

- **Lane Annotations**  
  - Interactive lane annotation polyline tool, JSONL format.

- **Obstacle & Object Annotation** 
  - Labeling and Annotation of multiple zones.   
  - Multi-class Support: `drivable_area, car, sign, lights`.  
  - Polygon overlay rendering with JSONL export.  
  - Incremental editing per frame.  

- **Cropping Tool for Traffic Signs**  
  - Manual fast ROI selection.
  - Class assignment and output file stored.  
 
- **Synthetic Capture (Carla/object_annotations.py)**  💀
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