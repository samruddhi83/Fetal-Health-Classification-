# Fetal Health Classification

## Project Overview
This project aims to classify fetal health into three categories (Normal, Suspect, or Pathological) using Cardiotocography (CTG) data. Cardiotocograms are a simple and cost-accessible option to assess fetal health, allowing healthcare professionals to take action in order to prevent child and maternal mortality.

The classification model was built using a dataset containing over 2,000 records of fetal health features extracted from CTG exams.

## Dataset Information
The dataset consists of features extracted from Cardiotocogram exams, which were then classified by three expert obstetricians into 3 classes:
- **1: Normal**
- **2: Suspect**
- **3: Pathological**

Key features include:
- Baseline Fetal Heart Rate (FHR)
- Accelerations and Decelerations
- Fetal Movement
- Uterine Contractions
- Histogram statistics of the heart rate

## Setup and Installation

### Prerequisites
- Python 3.8+
- Jupyter Notebook or JupyterLab

### Installation
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd Fetal-health-classification
   ```

2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage
1. Open the Jupyter Notebook:
   ```bash
   jupyter notebook Fetal-Health.ipynb
   ```
2. Run all cells to execute the data preprocessing, exploratory analysis, and model training.

## Model
The project implements a **Random Forest Classifier** which has been optimized for the best performance. The model is saved as `optimized_fetal_health_model.pkl` for later use or deployment.

## Visualizations
The analysis includes several visualizations to understand the data better, such as:
- **Correlation Heatmap**: Visualizing the relationships between different features.
- **Distribution Plots**: Analysis of fetal health classes.

![Correlation Heatmap](correlation_heatmap_fetal_health.png)

## License
This project is open-source and available under the MIT License.
