
**Controls list for the annotation tools**
___
## obstacle_anotations.py

**Controls (verify in script and Terminal)**
- Left click: add vertex
- Enter / finalize key: close polygon
- T (or cycle key): next class
- D: delete last vertex
- C: clear in‑progress polygon
- S: save
- N / Q: next / quit
___

## lane_annotations.py

**Typical Controls (verify in script and Terminal)**
- Left click: add point
- A (or finalize key): commit current lane
- F / N: finish frame & next
- D: delete last point
- C / R: clear current / all lanes
- S: save
___

## signals_cutter.py 

**Mouse:**
- Click & drag left button: draw ROI rectangle
- On release it has cropped that section.
- Click S to force save that crop.
- Right click or Esc (while drawing): cancel current ROI

**Keyboard:**
- 0–9 assign class (SEAME/SEAMEsignals/<ClassName>/)
- N: next frame
- P: previous frame
- R: remove last (most recently added) crop on current frame
- D: delete selected crop (after selecting it, if selection supported)
- S: force save metadata to disk
- C: clear all crops on current frame (confirmation may or may not exist)
- L: list current crops (prints to terminal)
- A: toggle auto‑advance after each crop (if present)
- Q: quit (writes pending metadata before exit)
- H or ?: show help (if implemented)

**Suggested workflow:**
1. Press class key.
2. Draw ROI (as many and how many formats as you wish).
2. Repeat until done for frame click S to save.
3. Press N to advance.