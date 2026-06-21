# Phishing Email Detection Model

A Scikit-learn project that classifies emails as **Phishing** or **Safe** using:
- TF-IDF text features
- URL/domain-based handcrafted features
- Logistic Regression classifier
- Accuracy, classification report, and confusion matrix
- Simple CLI predictor for testing new email text

## Features
- Train on a CSV dataset of emails
- Extract text + URL/email security signals
- Predict `Phishing` or `Safe`
- Save trained model and vectorizer
- Visualize confusion matrix

## Project Structure
```bash
phishing_email_detection_model/
├─ data/
│  └─ emails.csv
├─ models/
├─ outputs/
├─ src/
│  ├─ __init__.py
│  ├─ features.py
│  ├─ train.py
│  └─ predict.py
├─ requirements.txt
├─ .gitignore
└─ README.md
```

## Dataset format
CSV file with columns:
- `text` → email content
- `label` → `phishing` or `safe`

## Run in GitHub Codespaces / locally

### 1) Install dependencies
```bash
pip install -r requirements.txt
```

### 2) Train model
```bash
python src/train.py
```

### 3) Predict on a custom email
```bash
python src/predict.py --text "Urgent! Verify your bank account now at http://fake-login-example.com"
```

## Output files after training
- `models/phishing_model.joblib`
- `models/tfidf_vectorizer.joblib`
- `outputs/confusion_matrix.png`

## Notes
- The included dataset is a **starter sample dataset** for demo and GitHub upload.
- For better accuracy, replace `data/emails.csv` with a larger phishing-email dataset from Kaggle or your own collected dataset using the same columns.

## Suggested public datasets
- Nazario phishing corpus
- Kaggle phishing email datasets
- Enron email datasets + phishing examples

## License
MIT
