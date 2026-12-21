# Drone Detection and Kalman-Filter Tracking

**Ankit Goyal**

I built a computer vision pipeline that detects a small drone in recorded video and follows it across frames. YOLO11n predicts a bounding box in each frame, and a Kalman filter estimates where the drone will appear next when the detector briefly misses it.

**Stack** · Python, PyTorch, Ultralytics YOLO11, OpenCV, FilterPy

## Demo videos 

[Watch the drone detection and tracking demos on Google Drive](https://drive.google.com/drive/folders/1UK3joni_cLnY6AbZGuFZuEMnnSlaIpkj?usp=drive_link)

## What I built

- Fine-tuned a pretrained YOLO11n detector on DUT Anti-UAV images and measured how input resolution affected detection performance.
- Implemented a single-object tracker that uses the drone’s recent motion to bridge brief detection gaps and resume tracking after losing the drone.
- Compared the tracker with frame-by-frame YOLO detections on 20 benchmark videos and tested how tracking settings affected missed and false detections.

## Results

The detector achieved **90.7% mAP@0.5** on **2,200 held-out images** at a 1,280-pixel input size, compared with **89.0%** at 640 pixels.

| Tracking metric across 20 videos | YOLO alone | YOLO + Kalman filter |
| --- | ---: | ---: |
| Tracking success AUC ↑ | 0.634 | 0.640 |
| Frames with a false box when the drone was absent ↓ | 99% | 38% |

The false-box rates are averages across sequences with absent frames. Both tracking methods started with the benchmark’s annotated first-frame box.

## Run the notebook

1. Open Colab notebook in Google Colab. A GPU runtime is recommended for fine-tuning.
3. Select **Runtime → Run all**. The notebook installs additional dependencies, downloads the DUT Anti-UAV dataset, fine-tunes the detector, and runs the tracking evaluation.
4. Review the detection metrics, tracking plots, and rendered video. Change `VIDEO_NAME` in the rendering cell to view another benchmark sequence.
