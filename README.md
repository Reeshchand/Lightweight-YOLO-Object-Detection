# Lightweight YOLO Object Detection

This project tracks lightweight YOLO models for road scenes in fog, rain, snow and at night. Each model has its own directory with a training notebook and instructions.

## YOLOv8

The first experiment uses **YOLOv8n**, the nano variant of YOLOv8. It detects cars on the original ACDC split with 1,600 training images and 406 validation images.

| Version | Model | Task | Validation mAP@0.50 | Validation mAP@0.50–0.95 |
| --- | --- | --- | ---: | ---: |
| 1 | [YOLOv8n](YOLOv8/YOLOv8n/) | Car detection | 64.3% | 39.9% |

These scores come from the original training log. Compare future models on the same classes and data split.

## Run the baseline

Follow the [Kaggle setup instructions](YOLOv8/YOLOv8n/README.md) and open the [training notebook](YOLOv8/YOLOv8n/YOLOv8n_ACDC_Baseline.ipynb). The notebook checks the image and label pairs, fine-tunes the model for 15 epochs and evaluates the best checkpoint. The ACDC images, prepared labels and model weights are external to this repository.
