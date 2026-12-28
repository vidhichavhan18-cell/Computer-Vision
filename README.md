# Computer-Vision
This repository explores Computer Vision, which enables machines to understand images and videos. It covers image enhancement, smoothing, and feature extraction using HOG and SIFT. Topics include YOLO and R-CNN object detection and optical flow motion estimation. It also includes object and facial expression recognition, plus a mini project.

<h1 align="center">Computer Vision</h1>

<p align="center"><b>Image Enhancement · Feature Extraction · Object Detection · Motion Estimation · Recognition</b></p>

---

## Practicals

| No. | Practical |
|:---:|---|
| 1 | Grey Level Transformations for Image Enhancement |
| 2 | Image Smoothing using Convolution |
| 3 | Feature Extraction using Histogram of Oriented Gradients (HOG) |
| 4 | Scale Invariant Feature Transform (SIFT) |
| 5 | Object Detection using YOLO |
| 6 | Object Detection using R-CNN |
| 7 | Motion Estimation using Optical Flow |
| 8 | Object Recognition |
| 9 | Facial Expression Recognition |
| 10 | Mini Project |

---

## 1. Grey Level Transformations for Image Enhancement

<p align="center"><img src="https://raw.githubusercontent.com/opencv/opencv/16f4c7aef1524cb38dd9cfea8b82167116d648d0/doc/tutorials/core/basic_linear_transform/images/Basic_Linear_Transform_Tutorial_gamma_correction.jpg" alt="Gamma correction" width="700"></p>

## 2. Image Smoothing using Convolution

<p align="center"><img src="https://raw.githubusercontent.com/opencv/opencv/16f4c7aef1524cb38dd9cfea8b82167116d648d0/doc/py_tutorials/py_imgproc/py_filtering/images/gaussian.jpg" alt="Gaussian smoothing" width="500"></p>

## 3. Feature Extraction using Histogram of Oriented Gradients (HOG)

```mermaid
flowchart LR
    A["Input image"] --> B["Gradients"] --> C["Cell histograms"] --> D["Block normalisation"] --> E["Feature vector"]
```

## 4. Scale Invariant Feature Transform (SIFT)

<p align="center"><img src="https://raw.githubusercontent.com/opencv/opencv/16f4c7aef1524cb38dd9cfea8b82167116d648d0/doc/py_tutorials/py_features/py_sift_intro/images/sift_keypoints.jpg" alt="SIFT keypoints" width="550"></p>

## 5. Object Detection using YOLO

<p align="center"><img src="https://raw.githubusercontent.com/opencv/opencv/16f4c7aef1524cb38dd9cfea8b82167116d648d0/doc/tutorials/dnn/dnn_yolo/images/yolo.jpg" alt="YOLO object detection" width="600"></p>

## 6. Object Detection using R-CNN

```mermaid
flowchart LR
    A["Input image"] --> B["Region proposals"] --> C["CNN features"] --> D["SVM classifier"] --> E["Bounding box regression"]
```

## 7. Motion Estimation using Optical Flow

<p align="center"><img src="https://raw.githubusercontent.com/opencv/opencv/16f4c7aef1524cb38dd9cfea8b82167116d648d0/doc/images/opticalflow_lk.jpg" alt="Optical flow" width="500"></p>

## 8. Object Recognition

<p align="center"><img src="https://raw.githubusercontent.com/opencv/opencv/16f4c7aef1524cb38dd9cfea8b82167116d648d0/doc/tutorials/dnn/dnn_pytorch_tf_classification/images/tf_mobilenet_opencv_test_res.jpg" alt="Object recognition" width="500"></p>

## 9. Facial Expression Recognition

```mermaid
flowchart LR
    A["Input image"] --> B["Face detection"] --> C["CNN"] --> D["Happy / Sad / Angry"]
```

## 10. Mini Project

| Project | Description |
|---|---|
| Face Recognition System | Attendance system using face detection and CNN-based recognition |
| Real-Time Object Recognition System | YOLO on webcam input with labels and confidence scores |
| Facial Expression Recognition System | Emotion detection using a deep learning model |
| Intelligent Motion Detection System | Moving object detection and highlighting using optical flow |
