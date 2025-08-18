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


# Placeholder for total Dependencies.


### Dependencies (Grouped)

Core (frame IO / math):
- opencv-python
- numpy
- scikit-image (SSIM in extraction)
- Pillow (implicit via torchvision if needed)

Annotation GUI:
- opencv-python (mouse/keyboard callbacks)

ML / Datasets:
- torch
- torchvision
- albumentations

Synthetic (CARLA only):
- carla (Python API)
- pygame

Utility / Optional:
- matplotlib (debug viz)
- pandas (optional analytics)
- tqdm (optional progress)
- onnx / onnxruntime / timm / scikit-learn (only if used downstream)


### Minimal Install (SEAME only)
```bash
pip install opencv-python numpy scikit-image torch torchvision albumentations
```

### Full Install (SEAME + CARLA)
```bash
pip install opencv-python numpy scikit-image torch torchvision albumentations pygame
# Add CARLA egg/wheel to PYTHONPATH (per CARLA docs)
```

### Environment Tips
- Use a virtual environment: `python -m venv .venv && source .venv/bin/activate`
- Verify OpenCV GUI works on macOS: may need `pip install opencv-python-headless` replaced with full build if GUI missing.
- For CARLA: start server before running `object_annotations.py` (`./CarlaUE4.sh -quality-level=Epic`).

---
For detailed workflows use the wiki links above.