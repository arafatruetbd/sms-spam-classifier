# SMS Spam Classifier

This project classifies SMS messages as **spam** or **ham** using **TF-IDF** and **Multinomial Naive Bayes**.  
It is beginner-friendly and demonstrates text preprocessing, vectorization, and probability-based classification.

## Dataset

The dataset used is the [SMS Spam Collection Dataset](https://archive.ics.uci.edu/ml/datasets/sms+spam+collection) from UCI, which has two columns: `label` and `message`.

## Features

- **TF-IDF Vectorization:** Converts text into numeric feature vectors.  
- **Multinomial Naive Bayes:** Trains a simple probabilistic model for text classification.  
- **Evaluation Metrics:** Accuracy, Precision, Recall, F1-score, Confusion Matrix.

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/arafatruetbd/sms-spam-classifier.git
cd sms-spam-classifier
````

2. Install required packages:

```bash
pip install -r requirements.txt
```

3. Open `sms_spam_nb.ipynb` in Jupyter Notebook or Google Colab.
4. Run the notebook step by step to train the model and test predictions.

## Example Prediction

```python
test_message = "win free lottery now"
prediction = model.predict(vectorizer.transform([test_message]))
print(prediction)  # Output: [1] → Spam
```

## Folder Structure

```
sms-spam-classifier/
│
├── sms_spam_nb.ipynb
├── requirements.txt
└── README.md
```

## Author

Arfat Hossain
GitHub: [arafatruetbd](https://github.com/arafatruetbd)

