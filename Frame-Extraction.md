**Tool:** `SEAME/extract_frames.py`  
**Purpose:** Extract and save only visually distinct frames from the raw video, reduce annotation workload.

---
# Process
- Input video (e.g., `SEAME/assets/video.mp4`).
- OpenCV reads frames; first frame always saved.
- Convert each candidate to grayscale.
- Compute SSIM vs last saved frame.
- Save frame when `SSIM < similarity_threshold`, otherwise skip.
- Optionally process every Nth frame via `skip_frames`.
- Write sequential zero‑padded filenames into the output folder.
- Adjustable parameters to fit different video lengths and slow car movements.

---
## Output
- Populates `SEAME/frames/` folder.
- Pruned set of images (e.g., `SEAME/frames/frame_000123.jpg`).
- Console summary: total processed, saved, retention percentage.

---
## Key Parameters
| Name | Description | Typical |
|------|-------------|---------|
| `video_path` | Input video path | `assets/video.mp4` |
| `output_folder` | Destination directory | `frames` |
| `similarity_threshold` | Save if SSIM below this | 0.80–0.90 |
| `skip_frames` | Process every Nth frame | 1 |
| (optional) `prefix` | Filename prefix | frame |
| (optional) `zfill` | Zero padding width | 6 |

---
## Usage
**Basic:**
- Manually change parameters and paths.
- Run the program in the folder depending on the use of relative or absolute paths.

```bash
python SEAME/extract_frames.py
```

**Checklist:**
- Verify video path.
- Choose output folder.
- Tune `similarity_threshold` (higher = fewer frames).
- Adjust `skip_frames` for long videos.

---
##Requirements
- Python >= 3.7
- opencv-python >= 4.5
- numpy >= 1.19
- scikit-image >= 0.18
