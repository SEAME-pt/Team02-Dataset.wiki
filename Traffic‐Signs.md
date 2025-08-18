___

# Traffic Signs and Traffic Lights

**Summary**:

This tool allows a fast paced creation of multiple images from objects of interest, the user selected ROI is saved to the correct location and with the desired class tag to ease the downstream process of machine learning training.

- **Purpose:** Create a classification dataset of isolated traffic signs and lights from annotated frames via manual region-of-interest cropping.
- **Tool:** `SEAME/signals_cutter.py` 

___
### Process
- Input: `frames/` directory.
- Displays current frame; user drags or clicks to define crop rectangle (ROI).
- Assign class (e.g., SpeedLimit, Stop, TrafficLight, etc.).
- Crop saved into `SEAMEsignals/<ClassName>/`.
- Metadata entry appended to `SEAMEsignals/crop_metadata.json`:
- Frame reference, bbox coordinates, class info, timestamp.
- Navigation keys shown on terminal.
___
### Output
- Directory tree of class-organized images.
- `crop_metadata.json` summarizing all crops (auditing, balancing, training splits).
- Basis for sign/light classifier training sets.
___
### Key Features
- Fast manual collection without needing full-image bounding box annotation JSON.
- Class folder structure immediately compatible with many training loaders.
- Rich metadata retained for potential merging into other schemas later.
___
### Usage
1. Define / confirm class.
2. Run tool and create balanced samples.
3. Periodically review `crop_metadata.json` for duplicates or mislabels.
4. Edit the code to add or remove classes.
5. A fast visual check of each class should be made to ensure no miss labeled elements.

**For a more detailed explanation on the keyboard controls click ->** [Controls](https://github.com/SEAME-pt/Team02-Dataset/wiki/Usage-Controls)