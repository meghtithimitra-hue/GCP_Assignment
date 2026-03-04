# GCP_Assignment
## Overview

This project implements an automated pipeline to detect Ground Control Point (GCP) markers in aerial drone imagery and estimate:

The pixel coordinates (x, y) of the marker center

The shape of the marker

Possible marker shapes:

Cross
Square
L-Shaped

GCP markers are used in aerial surveying and photogrammetry workflows to anchor drone imagery to precise geographic coordinates. Automating their detection helps accelerate large-scale mapping and reconstruction pipelines.

The final output of the system is a predictions.json file that matches the format of the training annotations.

## Approach

The solution follows a standard computer vision object detection pipeline:

EDA → Label conversion → Model training → Inference → JSON prediction generation

## Exploratory Data Analysis (EDA)

The dataset contains high-resolution aerial images organized in a nested structure:

project_name/survey_name/gcp_id/image.JPG

During EDA, the following characteristics were observed:

Images are high resolution (~4096×3000 pixels).

GCP markers occupy a very small region of the image.

Labels provide only the center coordinates, not bounding boxes.

Dataset contains three marker shapes:

Cross

Square

L-Shaped

To verify annotation correctness, sample images were visualized by overlaying the provided center coordinates.

## Label Conversion

Since object detection models require bounding boxes, the provided center coordinates were converted to bounding boxes.

For each annotation:

(x_center, y_center) → bounding box

A fixed-size bounding box was generated around the marker center.

The dataset was then converted to YOLO training format.

## Model Architecture

The model used for this task is:

YOLOv8n (Ultralytics)

Reasons for selecting YOLOv8:

Efficient and lightweight architecture

Strong performance on small object detection

Easy training and inference pipeline

Well suited for high-resolution aerial imagery

## Training Strategy

Training configuration:

Parameter	Value
Model	YOLOv8n
Epochs	40
Image Size	1024
Batch Size	8
Device	GPU

Loss components optimized during training include:

Bounding box regression

Classification loss

Distribution focal loss

## Inference Pipeline

During inference:

The trained YOLO model detects a bounding box around the GCP marker.

The center of the predicted bounding box is calculated.

The predicted class label determines the marker shape.

The final predictions are written to predictions.json.

Example output:

{
 
  "project/survey/gcp/image.JPG": {
  
    "mark": {
    
      "x": 1234.5,
      
      "y": 678.9
    
    },
    
    "verified_shape": "Square"

  }

}
## Dataset Handling & Limitations

The dataset contains a large number of high-resolution images organized in deeply nested directory structures.

Due to Google Drive access permissions and upload bandwidth limitations in the execution environment, only a subset of the training dataset (specifically the Adani GP-III CG project folder) could be successfully uploaded and used for training during experimentation.

The pipeline was designed to handle the full dataset structure, but model training was performed on this subset because:

Several project folders in the provided Drive link required additional permissions for automated download.

Uploading the full dataset to the notebook environment was extremely slow due to file size and network constraints.

Despite this limitation, the implemented system supports the complete dataset structure and can be trained on the full dataset when access constraints are resolved.

## Evaluation Metrics

Training on the available subset produced the following metrics:

Metric	Value

Precision	~0.98

Recall	~0.98

mAP50	~0.99

These results indicate strong detection performance on the training subset.

## Future Improvements

With full dataset access and additional training time, the following improvements could be explored:

Training on the complete dataset

Multi-scale training for better small-object detection

Keypoint-based center prediction

Data augmentation for improved robustness

Separate classification head for marker shape

## Conclusion

This project demonstrates an end-to-end pipeline for detecting Ground Control Point markers in aerial imagery and estimating their center coordinates and shape.

The system successfully handles real-world dataset complexity and produces structured predictions compatible with photogrammetry workflows.
