# Cell Image Preprocessing & Classification Explorer

[Run the app and view the source](https://github.com/Tc2O7/cell-image-explorer) · [Back to portfolio](../../README.md)

DATA3888, Semester 1 2025. University of Sydney.

## Background

Our group studied how image preprocessing affects the classification of three types of H&E image patches. We compared several preprocessing methods and trained CNNs on the resulting images.

I did some exploratory work early in the semester, then focused on building the Shiny for Python application. I wrote the interface and server logic, integrated the models trained by the team, and implemented all the interactive features.

## The application

There are two main pages, Preprocessing and Prediction.

- Explore seven image transformations and apply up to two in sequence. Compare both versions of the image and download the result.
- Choose one of eight CNN configurations, including the baseline, and run inference on up to ten images at once.
- View the predicted classes, confidence scores, processed inputs and input-gradient saliency maps. Export the results for further inspection.

I kept the interactive preprocessing experiments separate from model inference because each CNN expects the preprocessing used during its training.

## How it fits together

```mermaid
flowchart TD
    Upload[Image upload or sample] --> Explore[Preprocessing controls]
    Explore --> Preview[Original and processed preview]
    Preview --> Export[Download image]
    Upload --> Model[Choose CNN configuration]
    Model --> Prep[Model-specific input preparation]
    Prep --> Inference[CNN inference]
    Inference --> Result[Predicted class and confidence]
    Inference --> Gradient[TensorFlow input gradients]
    Result --> Display[Result views and exports]
    Gradient --> Display
```

I used Python, Shiny, TensorFlow, Keras, OpenCV, scikit-image, NumPy and Pillow. Shiny's reactive state helped keep the settings and prediction displays in sync.

The [public version](https://github.com/Tc2O7/cell-image-explorer) includes the eight coursework models, a CC0 example image and a new Grad-CAM view. There is also an optional synthetic demo. The original training dataset is not included.
