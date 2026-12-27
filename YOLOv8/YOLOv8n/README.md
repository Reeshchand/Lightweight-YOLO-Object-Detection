# YOLO object detection in adverse weather

Version 1 fine-tunes **YOLOv8n** to detect cars in fog, night, rain and snow using ACDC road images. The notebook uses the original car-only split and standard Ultralytics training settings from the first full baseline run.

[Open the training notebook](YOLOv8n_ACDC_Baseline.ipynb)

## Reproduce the baseline

1. Import the notebook into Kaggle, enable a GPU and allow internet access for Ultralytics and `yolov8n.pt`.
2. Attach the extracted `kaggle-acdc-transfer-zip-reesh` and `rgb-anon-trainvaltest-zip-reesh` inputs. The first supplies the original manifest, staging script and car labels. The second supplies the ACDC images. Adjust the two paths in the notebook if the mounts differ.
3. Run the cells in order. The notebook checks 1,600 training images and 406 validation images, then trains for 15 epochs at 640 pixels with batch size 8, freeze 10 and seed 0.
4. Download `weights/best.pt`, `weights/last.pt` and `results.csv` from the run directory printed after training. Each run gets a separate directory.

## Original validation result

The October 2026 Kaggle log for the best checkpoint reported the following scores on 406 validation images with 1,865 car instances.

| Precision | Recall | mAP@0.50 | mAP@0.50–0.95 |
| ---: | ---: | ---: | ---: |
| 77.0% | 56.0% | 64.3% | 39.9% |

The original run used Ultralytics 8.4.177 and PyTorch 2.11.0+cu128 on a Tesla T4. The repository contains the cleaned notebook and run instructions. Datasets and checkpoints stay outside Git.
