# Phishing-Email-Detector
Developed an interpretable NLP-based phishing email detection system that classifies emails as phishing or legitimate while highlighting suspicious keywords behind each prediction.

Dataset
Source: Kaggle — Email Spam Classification Dataset (balaka18)
Size: 33,000+ emails
Labels: 0 = Ham (legitimate)     1 = Spam / Phishing
Format: CSV with raw email text and label column

` Overview
Step 1 — Text Preprocessing
-	Convert all text to lowercase
-	Replace URLs with token 'url'
-	Replace email addresses with token 'email'
-	Replace numbers with token 'num'
-	Remove special characters and punctuation
-	Remove English stopwords using NLTK
-	Apply Porter Stemming to reduce words to root form

Step 2 — TF-IDF Vectorization
-	10,000 features, unigrams and bigrams, sublinear TF scaling
-	80/20 stratified train-test split

Step 3 — Model Training
-	Multinomial Naive Bayes (alpha = 0.1)
-	Logistic Regression (C = 1.0, max_iter = 1000)

Step 4 — Evaluation and Explainability
-	Accuracy, Precision, Recall, F1-Score comparison
-	Confusion matrices for both models
-	Top phishing keywords by Logistic Regression coefficient

Model Comparison
Model	Accuracy	Precision	Recall
Naive Bayes	1.0000	1.0000	1.0000
Logistic Regression	1.0000	1.0000	1.0000

Note: Both models achieved perfect scores on this dataset, which is expected given the clean and well-separated nature of the Kaggle benchmark. In real-world deployment, performance would be lower due to adversarial phrasing, label noise, and evolving phishing tactics. Logistic Regression is preferred in production for its interpretable coefficients and calibrated probability outputs.

F1-Score Summary
Naive Bayes F1-Score: 1.0000
Logistic Regression F1-Score: 1.0000

Keyword Explainability
The model uses Logistic Regression coefficients to identify the words most strongly associated with phishing emails. This makes the classifier transparent — for each prediction, a reviewer can inspect which terms contributed most to the classification decision.

Top phishing signal words: click, free, win, verify, account, urgent, offer, prize, url, password

Visualizations saved as: keyword_explainability.png, confusion_matrices.png, metrics_comparison.png

Example Predictions
Email: "Congratulations! You have won a $1000 gift card. Click here to claim now."
Prediction: PHISHING   (confidence > 99%)

Email: "Hi team, please find the meeting notes attached. Let me know if you have any questions."
Prediction: LEGITIMATE   (confidence > 99%)

Email: "URGENT: Your account has been compromised. Verify your password immediately at secure-login.xyz"
Prediction: PHISHING   (confidence > 99%)

Project Structure
phishing_email_detector.ipynb   —   Main notebook with all steps
emails.csv   —   Dataset (download from Kaggle)
README.md   —   Project documentation
confusion_matrices.png   —   Saved confusion matrix plots
keyword_explainability.png   —   Top phishing keyword chart
metrics_comparison.png   —   Bar chart comparing both models

Technology Stack
scikit-learn   —   TF-IDF vectorizer, Naive Bayes, Logistic Regression, evaluation metrics
NLTK   —   Stopword removal, Porter Stemmer
pandas / numpy   —   Data loading and manipulation
matplotlib / seaborn   —   Confusion matrices and metric charts
Jupyter Notebook   —   Interactive development environment

Future Improvements
-	Add BERT or DistilBERT for contextual, semantic email understanding
-	Build a Streamlit or Flask web interface for live email scanning
-	Incorporate email metadata — sender domain, header analysis, IP reputation
-	Test on newer phishing datasets to evaluate temporal generalization
-	Add LIME or SHAP for per-email local explainability
-	Explore ensemble methods such as stacking Naive Bayes and Logistic Regression

  4 Screenchots:
  <img width="1324" height="580" alt="image" src="https://github.com/user-attachments/assets/af606585-4e58-402b-9958-2cedd1ad2f45" />
<img width="1330" height="449" alt="image" src="https://github.com/user-attachments/assets/19806670-78c0-4136-b74a-d6c4fb6c0d73" />
<img width="1242" height="625" alt="image" src="https://github.com/user-attachments/assets/e14c5fd8-69af-48d2-b488-8f02115bdde5" />
<img width="1322" height="438" alt="image" src="https://github.com/user-attachments/assets/20328d93-615c-4550-86e1-f7a33fffe98b" />


