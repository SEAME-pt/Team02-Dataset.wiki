**Data Format**

The data generated data has followed standards that allow it to be used and amplified using some processes allowing greater availability and variation across the data that is feed to ou Machine Learning pipelines.

## Main topics:

   **which of these should be at the wiki Home and which are not real?**

- [Data-Formats]() – TuSimple lane JSONL, multi-class polygon JSONL, sign crops, CARLA masks.
- [Dataset-Loaders]() – PyTorch loader APIs, tensor shapes, augmentations  
- [Synthetic-Capture]() Carla virtual driving video recording.
___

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
