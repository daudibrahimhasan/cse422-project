# CSE422 | Heart Disease Classification and Clustering

This Fall 2026 project uses the supplied 8.csv to predict whether a record has a heart disease label and to see how much of that label structure clustering can recover.

## Run the project

1. Open [Heart_Disease_Project.ipynb](Heart_Disease_Project.ipynb) in Jupyter or Google Colab.
2. Keep [8.csv](8.csv) beside the notebook. In Colab, upload the CSV to the session.
3. Run all cells. The notebook uses pandas, matplotlib, and scikit-learn (1.2 or later). It includes the saved outputs and viva notes.

The [project report](Heart_Disease_Project_Report.pdf) describes the preprocessing, training and evaluation. The RBF SVM reached 85.9% accuracy and 0.881 F1 on the held-out binary test set. The notebook also compares the original five-class labels, performance across held-out cohorts, and two clustering methods.

The [UCI Heart Disease documentation](https://archive.ics.uci.edu/dataset/45/heart+disease) describes the original cohorts and target coding. The experiments use the course-supplied CSV.
