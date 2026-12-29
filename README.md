# Driver monitoring · YOLOv10n baseline

How well does a small detector distinguish open eyes, closed eyes, faces, phones and yawns? This four-epoch run establishes the five-class baseline for the [Jetson driver monitor](https://github.com/donald-lin/yolo-dms-smoke). The later prototype adds a sixth class for smoking.

## Validation results

YOLOv10n · 640 × 640 input · batch size 16 · pretrained weights · seed 0

| Epoch | Precision | Recall | mAP@50 | mAP@50–95 |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 71.34% | 74.32% | 77.11% | 50.55% |
| 2 | 78.21% | 78.23% | 82.94% | 56.23% |
| 3 | 84.67% | 82.42% | 88.11% | 66.46% |
| 4 | 88.06% | 85.41% | 91.25% | 72.34% |

[Raw metrics](DMS_Thesis/YOLOv10_Control2/results.csv) · [Run configuration](DMS_Thesis/YOLOv10_Control2/args.yaml) · [Precision–recall curve](DMS_Thesis/YOLOv10_Control2/PR_curve.png) · [Normalized confusion matrix](DMS_Thesis/YOLOv10_Control2/confusion_matrix_normalized.png)

These scores describe bounding boxes on the validation split. They do not measure missed driving events, false alarms per hour or performance on unseen drivers. The six-class model needs its own evaluation.

## Reproduce the setup

1. Get [dataset version 1](https://universe.roboflow.com/yuan-sheng/dm7-umln0/dataset/1) in YOLO format. The [dataset configuration](data.yaml) records the source and CC BY 4.0 license.
2. Update the local paths in `data.yaml` and [train_v10.py](train_v10.py). The script targets CUDA device 0 and uses Ultralytics.
3. Run `python train_v10.py` from the repository root. Compare the generated metrics with the archived run above. Exact values can vary with the environment.

The original [checkpoint](DMS_Thesis/YOLOv10_Control2/weights/best.pt) and training logs are in `DMS_Thesis/YOLOv10_Control2/`.

## Related Fall-Detection Project

The robotic-dog fall-detection system uses a separate custom YOLO11s model. Its repository is private because the dataset contains real people's faces.
