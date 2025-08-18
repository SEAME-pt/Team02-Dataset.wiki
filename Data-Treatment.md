**Data Formating**

Thegenerated data follows standards that allow it to be used and augmented using some down the line processes allowing greater availability and variation to feed and better train ou ML models.

## Not mentioning in the homepage that maybe should:

- Data formatting for future use and integration with other parts – TuSimple lane JSONL, multi-class polygon JSONL, sign crops, CARLA masks.
- Dataset-Loaders things need explanations???? – PyTorch loader APIs, tensor shapes, augmentations  
___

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
