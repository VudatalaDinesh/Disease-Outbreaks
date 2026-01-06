# Disease Outbreak Prediction System

A comprehensive Machine Learning-powered web application for predicting disease outbreaks. This Streamlit-based application provides real-time predictions for three critical diseases: **Diabetes**, **Heart Disease**, and **Parkinson's Disease**.

## 🎯 Project Overview

This project leverages machine learning algorithms to predict the likelihood of disease outbreaks based on patient data. The application features an intuitive web interface that allows users to input patient information and receive instant predictions.

## ✨ Features

- **Multi-Disease Prediction**: Supports predictions for three different diseases
  - Diabetes Prediction
  - Heart Disease Prediction
  - Parkinson's Disease Prediction
  
- **User-Friendly Interface**: Clean and intuitive Streamlit web interface with sidebar navigation
- **Real-Time Predictions**: Instant results based on input parameters
- **Machine Learning Models**: Pre-trained models using scikit-learn
- **Interactive Forms**: Easy-to-use input forms for each disease type

## 🛠️ Technologies Used

- **Python 3.x**
- **Streamlit** - Web application framework
- **scikit-learn** - Machine learning library
- **NumPy** - Numerical computing
- **Pickle** - Model serialization

## 📋 Requirements

The project requires the following Python packages:

```
numpy==1.26.3
scikit-learn==1.3.2
streamlit==1.29.0
streamlit-option-menu==0.3.6
```

## 🚀 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/disease-outbreaks.git
   cd disease-outbreaks
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   streamlit run web.py
   ```

4. **Access the application**
   - The app will automatically open in your default web browser
   - If not, navigate to `http://localhost:8501`

## 📁 Project Structure

```
Disease Outbreaks/
├── web.py                          # Main Streamlit application
├── requirements.txt                # Python dependencies
├── training_models/                 # Trained ML models
│   ├── diabetes_model.sav
│   ├── heart_model.sav
│   └── parkinsons_model.sav
├── training_models/                 # Training notebooks
│   ├── diabetes.ipynb
│   ├── heart.ipynb
│   └── parkinsons.ipynb
└── Datasets/                       # Training datasets
    ├── diabetes.csv
    ├── heart.csv
    └── parkinsons.csv
```

## 💡 How to Use

1. **Launch the application** using `streamlit run web.py`
2. **Select a disease** from the sidebar menu (Diabetes, Heart Disease, or Parkinson's Disease)
3. **Enter the required parameters** in the input fields
4. **Click the prediction button** to get instant results
5. **View the prediction** displayed below the form

## 🔬 Disease Prediction Details

### Diabetes Prediction
Requires 8 parameters:
- Number of Pregnancies
- Glucose Level
- Blood Pressure
- Skin Thickness
- Insulin Level
- BMI Value
- Diabetes Pedigree Function
- Age

### Heart Disease Prediction
Requires 13 parameters:
- Age, Sex, CP (chest pain type)
- Trestbps, Chol (cholesterol), FBS
- Restecg, Thalach, Exang
- Oldpeak, Slope, CA, Thal

### Parkinson's Disease Prediction
Requires 22 voice-related parameters:
- MDVP (Mean/Max/Min fundamental frequency)
- Jitter and Shimmer measurements
- NHR, HNR (Noise-to-Harmonics ratios)
- RPDE, DFA (complexity measures)
- Spread1, Spread2, D2, PPE

## 📝 Model Training

The machine learning models were trained using Jupyter notebooks located in the `training_models/` directory. Each notebook contains:
- Data preprocessing
- Model training
- Model evaluation
- Model saving (.sav format)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

[Your Name]

## 🙏 Acknowledgments

- Datasets used for training the models
- Streamlit community for the excellent framework
- scikit-learn team for the ML library

---

**Note**: This application is for educational and research purposes. Always consult with healthcare professionals for medical diagnoses.

