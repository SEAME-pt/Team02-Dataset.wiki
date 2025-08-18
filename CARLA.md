**Object Annotation Tool** (`object_annotations.py`)

Automated synthetic capture script that connects to a running CARLA simulator to record paired RGB images and ground‑truth semantic segmentation masks (no manual labeling). Produces data for semantic segmentation; object detection use would require an additional box/instance derivation step.

___
## Features

- Direct integration with a running CARLA simulator
- Automatic capture of synchronized RGB frames and semantic ID masks
- Configurable capture frequency to control dataset size
- Autopilot driving plus spawned traffic for scene diversity
- Uses CARLA’s built‑in semantic segmentation (class IDs in single‑channel mask)
- Fully automatic: no manual annotation stage

___
## Usage

```bash
# From the Carla directory (ensure CARLA server is already running)
python object_annotations.py
```

**Tool Functionality:**
1. Connect to the CARLA server (must be started separately)
2. Spawn an ego vehicle (and optionally traffic) with RGB + semantic cameras
3. Enable autopilot for varied scenes
4. Tick the world and capture at configured intervals
5. Save RGB PNGs to `obj_dataset/images/`
6. Save semantic mask PNGs to `obj_dataset/masks/` (single channel, class IDs)

___
## Dependencies

Install Python deps:
```bash
pip install -r requirements.txt
```

**Requirements:**
- CARLA simulator (e.g. 0.9.13) running (`CarlaUE4.sh` / executable)
- CARLA Python API (egg/wheel on PYTHONPATH)
- pygame (display / event loop)
- opencv-python, numpy (image handling)

___
For setup details (downloading simulator, Python API linkage, versions) see the official [CARLA documentation](https://carla.readthedocs.io/).