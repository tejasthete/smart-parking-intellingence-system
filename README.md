# Smart Parking Intelligence System

A deep learning and computer vision project focused on detecting parking-space occupancy and developing an intelligent parking management system.

> **Project status:** In development 🚧

## Overview

The Smart Parking Intelligence System aims to automate parking-space monitoring using computer vision, deep learning, and data analytics.

The system will analyze parking-space images to determine whether individual spaces are vacant or occupied. Future modules will extend the system with vehicle detection, parking availability analytics, forecasting, and an interactive dashboard.

The project is being developed step by step, with an emphasis on understanding the data, building models, evaluating their performance, and creating a practical end-to-end application.

## Objectives

- Classify parking spaces as vacant or occupied.
- Develop a Convolutional Neural Network (CNN) for occupancy classification.
- Explore computer vision techniques using OpenCV.
- Experiment with vehicle detection using YOLO.
- Analyze parking availability across different weather conditions.
- Explore parking-demand forecasting.
- Build an interactive parking analytics dashboard.
- Develop an API for accessing parking information.

## Dataset

The initial dataset is **CNRPark+EXT**, containing cropped parking-space images with occupancy labels.

### Current dataset statistics

| Category | Images |
|---|---:|
| Vacant spaces (0) | 65,658 |
| Occupied spaces (1) | 79,307 |
| **Total** | **144,965** |

The dataset includes images captured under three weather conditions:

- Sunny
- Rainy
- Overcast

Each image has a corresponding occupancy label:

- `0` — Vacant
- `1` — Occupied

The dataset also provides label files for training, validation, testing, cameras, and weather conditions. The original train/validation/test split sizes are still being inspected.

**Dataset note:** The dataset files are not included in this repository. Obtain the dataset from its original provider and follow its applicable license and usage terms. Do not upload the full dataset to GitHub.

## Planned Technologies

| Area | Technologies |
|---|---|
| Programming | Python |
| Data analysis | NumPy, Pandas |
| Visualization | Matplotlib, Seaborn |
| Computer vision | OpenCV |
| Deep learning | TensorFlow / Keras |
| Machine learning | Scikit-learn |
| Vehicle detection | YOLO |
| Dashboard | Streamlit |
| API | FastAPI |
| Database | SQLite / PostgreSQL |
| Version control | Git and GitHub |

*Technologies may be adjusted as the project develops.*

## Project Structure

```text
smart-parking-intelligence-system/
│
├── dataset/
│   ├── raw/
│   ├── processed/
│   └── sample/
│
├── notebooks/
│   ├── 01_dataset_exploration.ipynb
│   ├── 02_opencv_baseline.ipynb
│   ├── 03_cnn_occupancy_classification.ipynb
│   ├── 04_yolo_vehicle_detection.ipynb
│   └── 05_parking_forecasting.ipynb
│
├── src/
│   ├── detection/
│   ├── slot_management/
│   ├── database/
│   ├── forecasting/
│   ├── anpr/
│   └── utils/
│
├── models/
│
├── dashboard/
│
├── api/
│
├── reports/
│
├── tests/
│
├── .gitignore
├── requirements.txt
└── README.md
```

*Folders and notebooks will be added as the corresponding modules are developed.*

## Development Roadmap

- [x] Download and extract the CNRPark+EXT dataset
- [x] Inspect the dataset folder structure
- [x] Visualize a sample parking-space image
- [x] Identify the occupancy labels and class counts
- [ ] Inspect training, validation, and test splits
- [ ] Perform exploratory data analysis
- [ ] Prepare and preprocess image data
- [ ] Develop a baseline occupancy classifier
- [ ] Build and train a CNN
- [ ] Evaluate the model using appropriate classification metrics
- [ ] Experiment with YOLO-based vehicle detection
- [ ] Develop parking availability analytics
- [ ] Explore time-series forecasting
- [ ] Build an interactive Streamlit dashboard
- [ ] Develop a FastAPI backend
- [ ] Integrate modules and test the complete application
- [ ] Prepare project documentation and demonstration

## Model Evaluation

The occupancy classification model will be evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix

Actual evaluation results will be documented here after model training and testing.

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/smart-parking-intelligence-system.git
```

Navigate into the project:

```bash
cd smart-parking-intelligence-system
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Follow the notebooks in numerical order as the project develops.

## Current Progress

The initial dataset exploration is complete. The extracted dataset contains 144,965 labelled parking-space images across sunny, rainy, and overcast conditions.

The next step is to inspect the supplied data splits and prepare the image data for model development.

## Future Scope

- Real-time parking occupancy monitoring
- Parking availability prediction
- Vehicle detection and tracking
- Number plate recognition
- Parking-duration analysis
- Intelligent parking recommendations

## Author

**Your Name**

GitHub: https://github.com/YOUR-USERNAME

LinkedIn: YOUR-LINKEDIN-PROFILE

---

*This project is being developed as a practical learning and portfolio project in Data Science, Deep Learning, and Computer Vision.*
