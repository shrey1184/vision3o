# vision3o

Advanced notebook-based dancer tracking using OpenCV, manual keypoint selection, ROI tracking, optical flow, and final video export with audio.

## Overview

This project contains a Jupyter notebook that tracks a dancer across a video and overlays a stylized machine-vision visualization:

- Manual body-point selection on the first frame
- Main dancer ROI tracking with CSRT
- Optional head and foot ROI tracking (advanced mode)
- Optical flow point tracking across frames
- Visual overlays:
	- Rectangular point markers with labels
	- Curved dotted skeleton arches
	- Motion trails
	- Decorative random blobs
- Video export and optional audio merge via FFmpeg

The implementation lives in `main.ipynb`.

## Project Structure

- `main.ipynb`: Complete implementation and execution flow
- `README.md`: Project documentation

## Features

### Base Tracker (`ManualPointTracker`)

- Selects a dancer ROI interactively
- Selects 8 body points in order:
	- Head, L_Shoulder, R_Shoulder, L_Elbow, R_Elbow, L_Knee, R_Knee, L_Foot
- Tracks points with Lucas-Kanade optical flow
- Draws white-bordered rectangular blobs and short motion trails
- Writes output video and attempts to add original audio

### Advanced Tracker (`AdvancedVisionTracker`)

- Extends base tracker with 15 points:
	- Head, Neck, L/R Shoulder, L/R Elbow, L/R Wrist, Chest, L/R Hip, L/R Knee, L/R Ankle
- Uses 3 ROI selections:
	- Main dancer ROI (tracking)
	- Head ROI (visual)
	- Foot ROI (visual)
- Adds advanced overlays:
	- Curved dotted skeleton arches (both sides)
	- Fading motion trails
	- Random decorative numeric blobs
	- Corner-style ROI markers
- Exports processed video and remuxes with audio into H.264 output

## Requirements

### System

- Linux/macOS/Windows with GUI access (OpenCV windows are interactive)
- Python 3.9+
- FFmpeg installed and available in PATH

### Python Packages

- `opencv-python`
- `numpy`
- `jupyter` (or use VS Code notebook runner)

## Installation

1. Clone and enter the project:

```bash
git clone <your-repo-url>
cd vision3o
```

2. Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

3. Install dependencies:

```bash
pip install --upgrade pip
pip install opencv-python numpy jupyter
```

4. Install FFmpeg:

```bash
sudo apt update
sudo apt install -y ffmpeg
```

5. Verify FFmpeg:

```bash
ffmpeg -version
```

## How to Run

1. Open the notebook:

```bash
jupyter notebook main.ipynb
```

Or open `main.ipynb` in VS Code and run cells in order.

2. Update the video path in the run cell before execution.

The notebook currently uses an absolute path in the last execution cell:

```python
video_path = '/home/shrey/Documents/vision3o/WhatsApp Video 2025-10-06 at 12.32.57 AM.mp4'
```

Change this to your local input file.

3. Run cells sequentially:

- Import dependencies
- Define `ManualPointTracker`
- Define `AdvancedVisionTracker`
- Execute the run cell

4. Interactive selection steps:

- Select ROI windows as prompted
- Click keypoints in exact requested order
- Press keys to continue when prompted

5. Processing begins and frames are displayed live.

- Press `q` in the display window to stop early.

## Output Files

Depending on codec availability and path configuration, outputs include:

- Intermediate processed video (`*_temp.mp4` / `*_temp.avi`)
- Final exported file (default in notebook run cell):
	- `advanced_vision_tracking.mp4`
- Audio-merged variant from base tracker:
	- `<name>_with_audio.<ext>`

Advanced flow attempts to produce H.264 + AAC output for wider compatibility.

## Key Implementation Notes

- Tracking uses `cv2.calcOpticalFlowPyrLK` on every frame.
- ROI stabilization uses `cv2.TrackerCSRT_create()`.
- Point filtering retains only points near tracked dancer bounds.
- Drawing order in advanced mode:
	1. Skeleton arches
	2. Decorative random blobs
	3. Motion trails
	4. Main point blobs and numeric labels

## Troubleshooting

### 1) `ffmpeg` not found

- Install FFmpeg and confirm with `ffmpeg -version`.
- If unavailable, processing still completes but output may have no audio.

### 2) Video writer fails for all codecs

- Ensure OpenCV video backend/codecs are installed.
- Try installing codec support packages on your OS.
- Keep output extension aligned with codec (`.mp4` for `mp4v`, `.avi` for `XVID/MJPG`).

### 3) ROI or point windows do not appear

- Run in a desktop session (not headless SSH without display forwarding).
- Test OpenCV GUI support separately with a tiny `cv2.imshow` script.

### 4) Tracking drift or point loss

- Select clean, high-contrast keypoints.
- Use tighter, cleaner ROI around the dancer.
- Reduce fast camera motion when possible.

### 5) Wrong input path

- Update `video_path` in the run cell to a valid local file.
- Prefer relative paths inside project when possible.

## Performance Tips

- Use videos with moderate resolution (e.g., 720p) for faster processing.
- Close other heavy apps while running real-time preview.
- For longer videos, keep the preview window responsive and avoid minimizing it repeatedly.

## Suggested Enhancements

- Save per-frame keypoint coordinates to CSV/JSON
- Add confidence scoring for each tracked point
- Replace manual point initialization with pose estimation (MediaPipe/OpenPose)
- Add CLI wrapper for batch processing

## License

No license file is currently included. Add a `LICENSE` file if you plan to share or distribute this project.