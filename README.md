# Coral Reef Health Monitoring - MATE 2020 ROV

Image-processing pipeline built for the ROV team's entry in **MATE 2020**, an international student underwater robotics competition (Remotely Operated Vehicle). One of the competition tasks was on coral reefs: detect **coral reef growth** and **bleaching** (pink areas turning white) by comparing a current image of the reef against previous data.

The repo also holds the YOLO work from the same period: a custom YOLOv2-tiny model trained to detect **coral reef** and **fish**, with the inference scripts used to test it.

## Pipeline

The idea is simple: if two pictures of the same reef are cleaned and aligned, then subtracting them leaves only what changed.

1. **Background removal.** The background sits in a narrow colour band, so every pixel inside that RGB range is set to black. Doing this first means the same area in both images subtracts to zero instead of adding noise.
2. **Alignment.** ORB keypoints, brute-force Hamming matching, keep the top 15% of matches by distance, then `cv2.findHomography` with RANSAC and `warpPerspective` (`homography.py`). Correctly aligned images subtract to black.
3. **Change detection.** Subtract the previous image from the current one and threshold the result.
4. **Growth vs. bleaching.** Subtract in the other direction and threshold, so new coral and bleached coral end up in separate masks.
5. **Contours.** Keep the largest contours and draw bounding boxes: **red for growth**, **green for bleaching** (`task_11.py`).

Figures from the original write-up:

<img width="718" height="262" alt="figure 1" src="https://github.com/user-attachments/assets/b5dd135d-fa08-4d54-9047-40f72361646a" />

<img width="707" height="274" alt="figure 2" src="https://github.com/user-attachments/assets/3de95da5-8b12-4abf-bb1a-77f4a24a3402" />

<img width="787" height="238" alt="figure 3" src="https://github.com/user-attachments/assets/3501f3b7-3945-4da8-ba64-1679ae04be4d" />

<img width="789" height="249" alt="figure 4" src="https://github.com/user-attachments/assets/40e1277e-701b-417a-9b8d-1ffbd20da4d0" />

<img width="409" height="246" alt="figure 5" src="https://github.com/user-attachments/assets/d0476956-af00-4fe9-a6e8-e6d6ff67f16f" />

<img width="691" height="252" alt="figure 6" src="https://github.com/user-attachments/assets/3214ac28-af86-4f9d-917e-053a0685bd5b" />

Figures from the YOLO training and testing:

<img width="510" height="238" alt="figure 7" src="https://github.com/user-attachments/assets/902775da-0556-49f4-83f7-9ad7f3676197" />

<img width="880" height="668" alt="figure 8" src="https://github.com/user-attachments/assets/6f4a681f-9e9e-4bd7-b22a-a64c6d2e15fc" />

<img width="748" height="302" alt="figure 9" src="https://github.com/user-attachments/assets/9e38766a-9302-4d63-a46e-e49971ac8864" />

<img width="591" height="419" alt="figure 10" src="https://github.com/user-attachments/assets/a2bc1f91-5fcb-4986-b376-b8dac5e20012" />

## Files

| File | What it does |
| --- | --- |
| `homography.py` | ORB + RANSAC alignment of the current image onto the reference image. Writes `aligned.jpg` and `matches.jpg`. |
| `task_1.py` | First pass: colour-range background masking, mask subtraction, threshold, one green bounding box on the largest change. |
| `task_11.py` | Full pipeline: growth (red) and bleaching (green) boxes drawn on both images. |
| `histogram based.py` | RGB channel and grayscale histograms, used to pick the background colour range. |
| `trial_2.py` | Resizes a folder of images and stacks them into one comparison sheet. |
| `yolo_2.py` | YOLOv2-tiny webcam demo with darkflow, prints FPS. |
| `yolo_3.py` | Rectangle-selector annotation tool that writes Pascal VOC XML (needs `generate_xml.py`). |
| `yolo_4.py`, `yolo_test.py` | Inference on a single image using the trained graph. |
| `train_com.txt` | The training command used for the custom model. |
| `yolov2-tiny-2.meta` | Metadata of the trained model: 2 classes (`Coral Reef`, `fish`), 416x416 input, anchors, region layer. |

## Run the classical pipeline

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 1. align the current image onto the previous data -> aligned.jpg
python homography.py --reference origin.png --image chang_1.png

# 2. growth (red) and bleaching (green) boxes
python task_11.py --original origin_2.jpg --aligned aligned.jpg
```

Image paths are arguments now; the defaults are the old hardcoded file names, so running with no arguments behaves as before. Add `--no-window` to skip the preview window on a headless machine.

## YOLO model

The detector is YOLOv2-tiny trained with [darkflow](https://github.com/thtrieu/darkflow) on a custom dataset with two classes, `Coral Reef` and `fish` (`yolov2-tiny-2.meta`), 416x416 input. Training command (`train_com.txt`):

```bash
python flow --model cfg/yolov2-tiny-2.cfg --load bin/yolov2-tiny.weights --train \
  --annotation train/Annotations --dataset train/Images --gpu 1.0 --epoch 30 --lr 0.001 --savepb
```

`--savepb` builds `built_graph/yolov2-tiny-2.pb`, which `yolo_4.py` and `yolo_test.py` load. The `.cfg`, the `.weights` and the annotated dataset are not in this repo, and darkflow needs TensorFlow 1.x, so this part is kept as the record of how the model was trained and tested rather than a one-command reproduction.

## Results

- Dataset: **[ ] images in total** (**[ ] coral reef, [ ] fish**). An earlier draft of this README said 77 images, then 67 coral and 93 fish, which does not add up - replace these with the real counts.
- Detection: the confidence score reached about **0.83** on some images. That is a confidence value, not accuracy or mAP.
- mAP@0.5: **[ ]** (fill in from the training log if available).
- The dataset was small, which limited the overall accuracy.

## Before publishing

- [ ] Repo description and topics: `computer-vision`, `opencv`, `yolo`, `object-detection`, `coral-reef`, `mate-rov`
- [ ] Consider the name `coral-reef-cv-detection`
- [ ] Fill in the dataset counts and mAP above
- [ ] Say whether this was the graduation project

## Notes

- `from skimage.measure import compare_ssim` was removed from `task_1.py` and `task_11.py`. It was never used, and `skimage.measure.compare_ssim` no longer exists (removed in scikit-image 0.18), so the scripts crashed on import with a recent scikit-image.
- `task_1.py`, `task_11.py` and `histogram based.py` take image paths as arguments now.
- `task_1.py` used to redraw the same largest contour once per contour (the `c = max(cnts, ...)` line inside the `for` loop). It now draws that one box once; the output is the same.
