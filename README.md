# Lung Cancer Prognosis Web Application

A Flask web application for multimodal lung cancer prognosis prediction using deep learning ensemble models.

## Overview

This application implements a multimodal lung cancer prognosis system that combines:
- CT scan images processed through a CNN (ResNet50)
- Clinical data processed through an MLP
- Genomic data processed through an autoencoder
- Late fusion ensemble for final prediction

The system predicts whether a patient belongs to a high-risk or low-risk prognosis group based on multimodal data.

## Features

- **Five-page interface**: Home, Prediction, Accuracy, More Info, and Data pages
- **Multimodal input support**: CT images, clinical data, and genomic data
- **Real-time prediction**: Instant risk category and probability output
- **Performance metrics**: Accuracy, AUC, and F1-score display
- **Responsive design**: Mobile-friendly interface using Bootstrap

## Pages

1. **Home**: Project overview and system architecture
2. **Prediction**: Upload multimodal data and get prognosis prediction
3. **Accuracy**: Performance metrics and model comparison
4. **More Info**: Technical details, methodology, and ethical considerations
5. **Data**: Dataset statistics and preprocessing pipeline

## Installation

1. Clone or copy the project files
2. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. Run the Flask application:
   ```bash
   python app.py
   ```

2. Open your browser and navigate to `http://localhost:5000`

3. Use the navigation menu to access different pages:
   - On the Prediction page, upload CT scan images, enter clinical data, and optionally upload genomic data to get prognosis predictions
   - View performance metrics on the Accuracy page
   - Learn more about the methodology on the More Info page
   - See dataset statistics on the Data page

## Technical Implementation

- **Backend**: Flask web framework with PyTorch models
- **Frontend**: Bootstrap 5 and Font Awesome for responsive UI
- **Models**: 
  - CNN for imaging features (ResNet50)
  - MLP for clinical data processing
  - Autoencoder for genomic data compression
  - Late fusion ensemble for final prediction

## Safety Notice

⚠️ **Important**: This system is designed for academic research and decision support purposes only. It is not intended for clinical diagnosis and should not be used as a substitute for professional medical judgment.

## Viva Preparation Notes

When explaining this system in an academic defense:

- Emphasize the multimodal approach and its benefits over single-modality systems
- Discuss the late fusion strategy and why it preserves modality-specific information
- Highlight the performance improvements achieved through ensemble methods
- Address ethical considerations and limitations of medical AI systems
- Explain the validation and testing methodologies used

## File Structure

```
lung_cancer_app/
├── app.py                    # Main Flask application
├── requirements.txt          # Python dependencies
├── README.md               # This file
├── model/                  # Trained model files (placeholder)
├── static/                 # CSS, JS, and image assets
│   ├── css/
│   └── images/
├── templates/              # HTML templates for all pages
│   ├── base.html          # Base template with common elements
│   ├── home.html          # Home page
│   ├── prediction.html    # Prediction page
│   ├── accuracy.html      # Accuracy metrics page
│   ├── more_info.html     # Detailed information page
│   └── data.html          # Dataset information page
└── utils/                  # Utility modules
    ├── model_integration.py # Model loading and prediction functions
    └── data_processing.py  # Data preprocessing functions
```