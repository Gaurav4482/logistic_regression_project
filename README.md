
# Logistic Regression Binary Classification

## Steps Performed:
1. **Data Loading & Cleaning**  
   - Loaded dataset from `data.csv`  
   - Removed unnecessary columns (`id`, `Unnamed: 32`)  
   - Mapped `diagnosis` column: M → 1, B → 0  

2. **Train/Test Split & Standardization**  
   - Split dataset into 80% train and 20% test  
   - Scaled features using `StandardScaler`  

3. **Model Training**  
   - Trained Logistic Regression model from `scikit-learn`  

4. **Evaluation**  
   - Confusion Matrix  
   - Classification Report (Precision, Recall, F1-score)  
   - ROC Curve & AUC Score  

## Results:
- **Accuracy:** ~97%
- **ROC-AUC:** ~0.997

![ROC Curve](roc_curve.png)

## Requirements:
```bash
pip install pandas scikit-learn matplotlib
```

## How to Run:
```bash
jupyter notebook logistic_regression.ipynb
```
