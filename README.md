# 🏭 FactoryGuard
### AI-Powered Industrial Steel Surface Defect Inspection

FactoryGuard is an AI-powered industrial inspection platform designed to classify steel surfaces and detect surface defects using deep learning and computer vision.

The application uses a sequential two-model AI pipeline that combines **EfficientNet-B0** for binary image classification and **YOLO26n** for surface defect detection.

FactoryGuard aims to provide an automated approach to industrial quality inspection through intelligent image analysis.

---

## 🚀 Features

- **Steel Image Classification:** Identifies whether an uploaded image contains a steel surface.
- **Non-Steel Image Rejection:** Rejects images that do not contain steel surfaces.
- **Automated Defect Detection:** Detects surface defects using YOLO26n.
- **Sequential AI Pipeline:** Integrates image classification and object detection.
- **Image Upload:** Allows users to submit images for inspection.
- **Defect Localization:** Displays detected defects using bounding boxes.
- **Confidence Scores:** Provides confidence scores for model predictions.
- **REST API Integration:** Connects AI inference with the frontend.
- **Responsive Interface:** Provides an interactive web-based inspection experience.

---

## 🧠 AI Architecture

FactoryGuard uses two deep learning models operating sequentially.

### 1. EfficientNet-B0 – Binary Image Classification

**Task:** Steel vs Non-Steel Classification

EfficientNet-B0 is the first stage of the inspection pipeline. It determines whether an uploaded image contains a valid steel surface.

**Classification outcomes:**

| Prediction | System Action |
|---|---|
| Steel | Continue to defect detection |
| Non-Steel | Reject the image |

Only images classified as steel proceed to the second stage.

### 2. YOLO26n – Object Detection

**Task:** Steel Surface Defect Detection

After successful steel classification, the image is passed to YOLO26n for defect detection.

The model identifies and localizes surface defects by generating:

- Predicted defect classes
- Bounding box coordinates
- Detection confidence scores

The resulting predictions are returned to the frontend for visualization.

---

## 🔄 Inspection Workflow

```text
             Upload Image
                  |
                  v
          EfficientNet-B0
                  |
                  v
          Binary Classification
                  |
             +----+----+
             |         |
           Steel    Non-Steel
             |         |
             v         v
           YOLO26n   Rejected
             |
             v
       Defect Detection
             |
             v
       Detection Results
             |
             v
       Frontend Display
```

---

## 🛠️ Technologies Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| Image Classification | EfficientNet-B0 |
| Object Detection | YOLO26n |
| Deep Learning | PyTorch |
| Computer Vision | OpenCV |
| Backend | FastAPI |
| Frontend | React |
| API Communication | REST API |
| Version Control | Git & GitHub |

---

## 📊 AI Models

| Model | Task | Architecture |
|---|---|---|
| EfficientNet-B0 | Steel vs Non-Steel Classification | CNN |
| YOLO26n | Surface Defect Detection | Object Detection |

The models operate in a sequential inference pipeline rather than independently processing every uploaded image.

---

## ⚙️ Installation and Setup

Follow these steps to run FactoryGuard locally.

### 1. Clone the Repository

```bash
git clone https://github.com/alisherml/FactoryGuard.git
cd FactoryGuard
```

### 2. Backend Setup

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the environment on Linux:

```bash
source venv/bin/activate
```

On Windows:

```bash
venv\Scripts\activate
```

Install backend dependencies:

```bash
pip install -r backend/requirements.txt
```

Start the backend using the configured application entry point.

For example, if your FastAPI entry point is `backend/app/main.py`:

```bash
uvicorn backend.app.main:app --reload
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

Open the local URL displayed by the frontend development server.

---

## 📦 Model Weights

FactoryGuard requires trained model weights for both AI models.

- **EfficientNet-B0:** Trained binary classification weights.
- **YOLO26n:** Trained object detection weights.

Make sure both model weight files are available at their configured paths before running the application.

Large model files can be hosted separately using GitHub Releases, Git LFS, or another suitable storage platform.

---

## 📸 Application Screenshots

Application screenshots and inspection examples can be added here to demonstrate the interface and AI detection results.

<!-- Add screenshots when available -->

---

## 🎯 Project Objectives

The main objectives of FactoryGuard are:

- Automate steel surface inspection using artificial intelligence.
- Validate uploaded images before defect detection.
- Identify and localize surface defects.
- Integrate multiple deep learning models into one inspection pipeline.
- Provide an accessible web-based industrial inspection platform.
- Support more efficient industrial quality control.

---

## 👨‍💻 Developer

**Ali Sher**

Artificial Intelligence & Computer Vision

- **GitHub:** [github.com/alisherml](https://github.com/alisherml)
- **LinkedIn:** [linkedin.com/in/alisherml](https://www.linkedin.com/in/alisherml/)

---

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

<p align="center">
  <b>FactoryGuard – Intelligent Industrial Quality Inspection</b>
  <br>
  Built with AI and Computer Vision.
</p>
