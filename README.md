# Vehicle Counting System

A computer-vision project that detects moving vehicles in traffic footage, tracks them across frames, and counts vehicles crossing a virtual line in both directions.

## Features

- Foreground extraction using OpenCV's MOG2 background subtractor.
- Morphological opening and closing to reduce noise and improve foreground regions.
- Contour-based vehicle candidate detection with area and bounding-box filters.
- Multi-object tracking using a Kalman filter for motion prediction.
- Hungarian algorithm (`linear_sum_assignment`) for matching detections to existing tracks.
- Virtual-line crossing logic for left-to-right and right-to-left counts.
- Annotated output video with bounding boxes, track IDs, direction counts, and total count.

## Project files

- `vehicle_counting_system.ipynb` — Google Colab/Jupyter notebook containing the implementation.
- `vehicle_counting_FINAL.mp4` — sample processed output video.

## Run in Google Colab

1. Upload `vehicle_counting_system.ipynb` to Google Colab.
2. Run the installation cell.
3. Run the video-download cell. The notebook downloads the traffic input video from Zenodo.
4. Run the remaining cells in order.
5. The final annotated video is saved as `vehicle_counting_FINAL.mp4` and can be downloaded using the notebook's final download cell.

The notebook currently uses Google Colab paths such as `/content/traffic_video.mp4` and includes a `google.colab.files` download cell, so Google Colab is the easiest environment to run it without edits.

## Dependencies

Install the Python packages with:

```bash
pip install opencv-python-headless numpy matplotlib scipy
```

The notebook also invokes `ffmpeg` to encode the final MP4. Google Colab commonly provides it; on another environment, install FFmpeg and ensure it is available on your system PATH.

## How it works

1. **Background subtraction:** MOG2 separates moving foreground objects from the static traffic-scene background.
2. **Noise cleanup:** Morphological opening and closing clean the foreground mask.
3. **Detection:** External contours are filtered by area and bounding-box dimensions; their centroids become detections.
4. **Tracking:** Each track uses a four-dimensional Kalman state (position and velocity). The Hungarian assignment algorithm associates detections with predicted track positions.
5. **Counting:** A vehicle is counted when its tracked centroid crosses the configured vertical line. Directional counts are maintained, and a track ID is counted at most once.

## Configuration

The notebook's implementation currently sets:
- Counting line x-coordinate: `400`
- Tracker maximum matching distance: `80` pixels
- Maximum missed frames before a track is removed: `15`
- Minimum track observations before counting: `3`

These values may need adjustment for videos with different dimensions, camera angles, or traffic density.

## Notes and limitations

- This is a classical computer-vision pipeline based on background subtraction and contour detections; it is not a deep-learning object detector.
- Detection quality depends on camera stability, lighting, shadows, object overlap, and the chosen filtering thresholds.
- The sample output video is included for demonstration. The notebook downloads its input traffic video separately from the source URL in the notebook.
