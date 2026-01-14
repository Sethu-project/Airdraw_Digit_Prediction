# ✨ Airdraw Digit Prediction Project

## 📌 Overview
This project focuses on predicting handwritten digits (0–9) drawn in the air using **accelerometer** and **gyroscope sensor data**.  
We collected **1100 CSV samples** (55 samples per digit), split evenly between accelerometer and gyroscope readings. 
These were merged into **550 combined files**, resampled, standardized, and used to train deep learning models.

The system allows a user to upload their own airdraw digit sensor file, and the trained model predicts the digit.


## 📂 Dataset
- **Total samples:** 1100 CSV files  
- **Accelerometer files:** 550  
- **Gyroscope files:** 550  
- **Merged files:** 550 (accelerometer + gyroscope combined)  
- **Resampling:** Each file resampled to **T200**  
- **Standardization:** Applied before training  


## 🧠 Models Tested
We experimented with multiple deep learning architectures:
- **CNN + LSTM hybrid**
- **1D CNN + GRU hybrid**


## ⚙️ Workflow
1. **Data Collection** → Sensor readings (accelerometer & gyroscope)  
2. **Preprocessing** → Resampling to T200, standardization  
3. **Model Training** → CNN+LSTM, 1D CNN+GRU  
4. **Evaluation** → Accuracy, Loss, Precision, Recall, F1 Score  
5. **Visualization** → Confusion Matrix to analyze digit classification performance  
6. **Deployment** → User uploads sensor file → Model predicts digit  


## 📊 Evaluation Metrics
- **Accuracy**  
- **Loss**  
- **Precision**  
- **Recall**  
- **F1 Score**  
- **Confusion Matrix** (digit-wise performance visualization)


## 🚀 Usage
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/airdraw-digit-prediction.git
   cd airdraw-digit-prediction

   🛠️ Tech Stack
- Python
- TensorFlow / Keras
- NumPy, Pandas
- Matplotlib, Seaborn

📌 Future Improvements
- Expand dataset with more diverse samples
- Experiment with Transformer-based architectures
- Deploy as a web app for real-time digit prediction

**#Requirments.txt**
# Core scientific stack
numpy
pandas
scipy
# Deep learning frameworks
tensorflow
keras
# Visualization
matplotlib
seaborn
# Metrics and evaluation
scikit-learn
# Utility
tqdm
