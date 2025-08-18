
**Tool: `SEAME/extract_frames.py` ** 
**Purpose:** Reduce redundancy in raw video by saving only frames that are visually distinct enough, making annotation more efficient.

---
**Input**:  
- Video file (e.g., `assets/video.mp4`) recorded in lab or driving sessions.  

**Process**:  
- Uses OpenCV to open and read frame-by-frame.  
- Convert frames to grayscale for efficient comparison.  
- Always save the first frame as a baseline.  
- Apply **Structural Similarity Index (SSIM)** against the last saved frame.  
- Checks the **similarity_threshold** to either skip or save the current frame.  
- Optionally skip frames in between using *skip_frames* for efficiency reduce total frame output in longer videos.  
- Output frames are sequentially named.  

**Output**:  
- A reduced set of image frames stored in the output folder (configurable).  
- Report on number of frames processed, number saved, and achieved compression ratio.  

**Key Features**:  
- Adjustable `similarity_threshold` (higher = fewer frames, more strict).  
- Adjustable `skip_frames` to downsample temporally and quantitatively.  
- Creates consistent file naming for downstream annotation tools.   

---

## Usage

- Confirm the name of the input file to match your target.
- Confirm name and frame numeration to fit your standards.
- Set the parameters to your needs.
- confirm or change frames output folder.
- Run the script in the folder or from other local depending on the use of relative or direct paths.

**Requirements**
Recommend creating virtual env for the dependencies.

- python>=3.7
- opencv-python>=4.5
- numpy>=1.19
- scikit-image>=0.18


