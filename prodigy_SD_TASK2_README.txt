README: Titanic Gender Submission Analysis
 Overview

This project analyzes the Titanic survival predictions provided in the file gender_submission p.txt.
The file comes from the Titanic Kaggle competition and contains two columns:

PassengerId – ID number of each passenger in the test set.

Survived – Prediction (0 = did not survive, 1 = survived).

The script:

Loads the submission file.

Shows the first few rows for verification.

Counts how many passengers were predicted as survived and not survived.

Calculates percentages of each prediction class.

(Optional) If the ground truth survival labels are available, it can also calculate prediction accuracy.

Requirements

Make sure you have Python installed (>=3.7).
Install dependencies with:

pip install pandas

 Files

gender_submission p.txt → Predictions file provided.

analyze_predictions.py → Python script for analyzing the predictions.

(Optional) test_labels.csv → True labels for passengers (PassengerId, Survived), if you want to check accuracy.

 Usage

Run the script in your terminal or IDE:

python analyze_predictions.py

 Script Explanation
1. Import libraries
import pandas as pd

2. Load predictions
df = pd.read_csv("gender_submission p.txt")

3. Preview the data
print(df.head())

4. Count predictions
print(df['Survived'].value_counts())

5. Percentages
print(df['Survived'].value_counts(normalize=True) * 100)

6. (Optional) Accuracy Check
true_labels = pd.read_csv("test_labels.csv")
merged = df.merge(true_labels, on="PassengerId", suffixes=("_pred", "_true"))
accuracy = (merged['Survived_pred'] == merged['Survived_true']).mean()
print("Accuracy:", accuracy)

 Example Output
Head of the data:
   PassengerId  Survived
0          892         0
1          893         1
2          894         0
3          895         0
4          896         1

Prediction counts:
0    266
1    152

Prediction percentages:
0    63.64
1    36.36
Name: Survived, dtype: float64

 Conclusion

This script gives quick insights into the predictions in gender_submission p.txt.

You can see how many survivors were predicted.

You can check the prediction balance.

With real labels, you can evaluate accuracy.