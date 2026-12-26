# Cell Image Preprocessing & Classification Explorer

[Back to portfolio](../../README.md)

DATA3888, Semester 1 2025 — team capstone project at the University of Sydney.

## Background

Our group looked at the effect of image preprocessing on histopathology image classification. We worked with three classes of H&E image patches and compared different preprocessing methods and classification models.

My main contribution was the Shiny for Python app. I did some early exploratory work, but spent most of the project building the application so that the preprocessing and model results could actually be explored interactively. All the app functionality was implemented by me; the training of the models was team work.

## The application

There are two main pages, Preprocessing and Prediction.

- The preprocessing page supports seven methods (normalisation, augmentation, segmentation, HOG, Gaussian smoothing and contrast enhancement among them). Users can apply up to two methods in sequence, compare the original and processed images, and download the result.
- The prediction page integrates eight trained Keras CNN configurations, including the no-preprocessing baseline. Users can upload up to ten images at once and choose the model to run. The app displays class predictions and confidence scores.
- Predictions can be viewed alongside the original image, the processed input, and an input-gradient saliency map. Processed images, predictions and visualisation outputs can be exported.

One important distinction was keeping the preprocessing experiment separate from the prediction workflow: the input to a trained model has to follow the preprocessing used for that model. The app does not claim that models were trained on every possible combination shown in the explorer.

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

Python, Shiny for Python, TensorFlow/Keras, OpenCV, scikit-image, NumPy and Pillow were the main tools used in the app. Shiny's reactive state was particularly useful for keeping the UI, selected settings and prediction displays in sync.

The saliency maps are input-gradient visualisations, not Grad-CAM. They show the model's local sensitivity rather than providing a clinical explanation. This was a research demonstration, not a clinical diagnostic system.

The original app, dataset and trained models are in a university project repository and aren't distributed here.
