
**Object Annotation Tool**: (`object_annotations.py`)

Automated tool that connects to the Carla simulator to capture RGB images and semantic segmentation masks for object detection and segmentation tasks.

___
### Features:**
- Direct integration with Carla simulator
- Automatic capture of RGB images with corresponding semantic segmentation masks
- Configurable capture frequency
- Autopilot driving for varied scene capture
- Semantic tag extraction for multiple object classes
- No manual annotation required - uses Carla's built-in segmentation

___
### Usage:

```bash
python object_annotations.py
```

**The tool will**
1. Connect to the Carla simulator (must be running)
2. Spawn a vehicle with attached RGB and semantic segmentation cameras
3. Enable autopilot for automated driving
4. Capture frames at specified intervals
5. Save RGB images to `obj_dataset/images/`
6. Save semantic masks to `obj_dataset/masks/`

___
## Dependencies
Install dependencies:
```bash
pip install -r requirements.txt
```

**Requirements:**
- Carla simulator (tested with version 0.9.13)
- Pygame for visualization
- Properly configured Carla Python API

___
For Carla tools, you'll also need to set up the Carla simulator and Python API as described in the [Carla documentation](https://carla.readthedocs.io/).