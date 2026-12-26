# Livestock Pose Estimation & Posture Recognition

[Back to portfolio](../../README.md)

COMP3988, Semester 2 2025 — client-based Advanced Computer Science Capstone at the University of Sydney.

## Background

The goal was to recognise cattle postures from images, concentrating on standing, lying and walking. I was responsible for the model development side of the team project. We used the publicly available [Dairy Cow dataset](https://www.kaggle.com/datasets/twisdu/dairy-cow) as the basis for model development.

I wanted to use the geometric information from pose estimation rather than just classify the full image. The eventual pipeline combined a pose model with two downstream classifiers: one trained on cattle crops and one using the estimated skeleton.

## Data preparation

The original dataset contained lots of duplicate and horizontally flipped images, including across the provided splits. Before training, I converted the annotations, checked label validity, and used exact hashes and mirror-aware perceptual hashes to identify duplicates. I prepared separate detection and pose datasets and checked the resulting splits. In total, the preparation workflow processed 4,120 raw image records; this is not a count of unique images.

## Model pipeline

```mermaid
flowchart TD
    Input[Image and pose annotations] --> Clean[Conversion and duplicate checks]
    Clean --> Split[Train, validation and test splits]
    Split --> Pose[Detection and YOLOv8m-Pose]
    Pose --> Crop[Cattle crop]
    Pose --> KP[16 skeletal keypoints]
    Crop --> CNN[ConvNeXt-Tiny]
    KP --> Geometry[136 geometric features]
    Geometry --> RF[Random Forest]
    CNN --> Fusion[Image and skeleton fusion]
    RF --> Fusion
    Fusion --> Output[Posture prediction]
```

The image branch uses ConvNeXt-Tiny and the skeletal branch uses a Random Forest over 136 engineered geometric features. I also investigated background compositing, rotation augmentation and different model combinations, and looked at failure cases rather than only overall accuracy.

## Evaluation

| Method | Macro-F1 on project test split |
| --- | ---: |
| Full-image baseline | 89.7% |
| Final image/skeleton fusion | 93.6% |

The pose-classification test split contained 154 images. These figures are specific to that split, not an independent field validation. In particular, standing and walking can be difficult to distinguish from a single static image; the final system was not a video-based behaviour tracker.

## Deliverables and my contribution

I built the core dataset and model-development workflow, the Streamlit inference/evaluation prototype, the CPU benchmarking workflow, and 12 notebooks covering the experiments and final pipeline. I also wrote the model and dataset overview documents for handover. A teammate built the final packaged application front end around the model work. The final product was a team delivery.

Python, PyTorch, Ultralytics YOLO, ConvNeXt, scikit-learn, OpenCV, Streamlit and Jupyter were the main tools. Training was carried out using GPU resources in Google Colab.

The original group repository, source code, images and weights are not included in this public write-up.
