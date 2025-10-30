# Lung Cancer Detection  
An AI-powered web application for early detection of lung cancer using CT / image data and machine learning.

## Table of Contents  
- [Overview](#overview)  
- [Features](#features)  
- [Architecture & Workflow](#architecture-&-workflow)  
- [Installation & Setup](#installation-&-setup)  
- [Usage](#usage)  
- [Dataset](#dataset)  
- [Model Training & Saving](#model-training-&-saving)  
- [Application Structure](#application-structure)  
- [Technologies Used](#technologies-used)  
- [Results & Performance](#results-&-performance)  
- [Future Work](#future-work)  
- [Contributing](#contributing)  
- [License](#license)  

## Overview  
Lung cancer remains one of the leading causes of cancer-related deaths worldwide. Early detection significantly improves survival rates. This project implements a machine learning solution to assist with the early diagnosis of lung cancer by analyzing medical image data (CT scans / lung image dataset) and offering a web interface for predictions.

## Features  
- Data preprocessing, feature extraction and model training to distinguish between malignant and benign cases.  
- A trained ML model (saved as `model.pkl`) for fast inference.  
- A Flask-based web application (`app.py`) with a simple UI for uploading images and getting predictions.  
- A responsive front-end with templates and static assets for clean user interaction.  
- Clear separation of modules: dataset handling, training notebook, web application.

## Architecture & Workflow  
1. **Dataset** is loaded and preprocessed (cleaning, normalization, resizing, augmentation, etc.).  
2. **Model Training**: A learning algorithm (e.g., Convolutional Neural Network or classical ML) is trained on the processed data, evaluated, and the best performing model is serialized (`model.pkl`).  
3. **Deployment**: `app.py` uses Flask to serve a web interface. On image upload/prediction request, the saved model is loaded, preprocessing is applied, and prediction is returned to the user.  
4. **User Interface**: Templates in `templates/` and assets in `static/` provide a user-friendly experience for medical practitioners or patients.

## Installation & Setup  
> Assuming you have Python 3.8+ installed.

```bash
# 1. Clone the repository  
git clone https://github.com/VedantKumar09/Lung-Cancer-Detection.git  
cd Lung-Cancer-Detection  

# 2. Create virtual environment (optional but recommended)  
python3 -m venv venv  
source venv/bin/activate   # On Windows: venv\Scripts\activate  

# 3. Install dependencies  
pip install -r requirements.txt  

# 4. Run the application  
python app.py  
←

Open your browser and go to http://localhost:5000/ (or the port shown) to use the web interface.

Usage

Navigate to the upload page.

Upload a lung image (CT scan / X-ray) conforming to size/format guidelines.

Submit for prediction.

View the result: the model will indicate whether the input image likely represents a benign or malignant case (plus probability/score if implemented).

Use the results for further medical evaluation (not a substitute for professional diagnosis).

Dataset

The dataset folder dataset/ contains the image files used for training.
(You should replace this bullet with specific details: e.g., “Contains 1,000 CT-scan images (500 benign, 500 malignant) from [source]…”)

Model Training & Saving

Training was carried out in the Jupyter notebook Lungscancer.ipynb.

Preprocessing steps include resizing to (224×224), normalization, and train-test split (80/20).

A model was trained (describe architecture if known) achieving an accuracy of ~XX% (update with your actual metric).

After evaluation, the model was saved as model.pkl.

The web application loads this serialized model to serve predictions in real time.

Application Structure
