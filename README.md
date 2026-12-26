# QSkill Internship: AI & Machine Learning Tasks

Internship period: 4 December 2026 to 4 January 2027

| Task | Dataset | Chosen model | Test result |
|---|---|---|---|
| 1. Iris Flower Classification | Iris (scikit-learn) | K-Nearest Neighbors | 93.3% accuracy |
| 2. Spam Mail Detector | SMS Spam Collection (UCI) | TF-IDF + Naive Bayes | 98.7% accuracy, 0.949 spam F1 |
| 3. House Price Prediction | California Housing | Linear Regression | R2 0.635, RMSE about $69,100 |

The brief asks for any 2 of the 3 tasks. All 3 are included.

## Structure
Each task folder has one notebook, already run with its outputs, and the charts it saves as PNG files. The datasets for tasks 2 and 3 are in their `data` folders. Iris loads from scikit-learn.

## How to run
```
pip install -r requirements.txt
jupyter notebook
```
Open a task's notebook and choose **Run All**.

## Dataset sources
- Iris: `sklearn.datasets.load_iris`
- SMS Spam Collection: UCI Machine Learning Repository, copy from github.com/justmarkham/pycon-2016-tutorial
- California Housing: 1990 US census data, copy from github.com/ageron/handson-ml2
