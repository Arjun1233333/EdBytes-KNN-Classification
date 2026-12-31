# K-Nearest Neighbours (KNN) Classification

### EdBytes AI & Machine Learning Internship – Task 3

## Project Overview
This project demonstrates the K-Nearest Neighbours (KNN) classification algorithm to predict clothing shirt sizes based on customer height and weight.

## Objectives
- Understand KNN classification.
- Calculate Euclidean distance manually.
- Identify the nearest neighbours.
- Implement majority voting.
- Compare manual predictions with Scikit-learn.
- Evaluate different K values.

## Dataset
- `train.csv` – Training dataset.
- `test.csv` – Testing dataset.

The dataset contains fictional shopper information, including height, weight, and shirt size.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Implementation
1. Loaded and explored the training and testing datasets.
2. Visualized shoppers using a scatter plot.
3. Calculated Euclidean distances manually.
4. Selected the three nearest neighbours.
5. Predicted shirt size using majority voting.
6. Verified the result using Scikit-learn's KNeighborsClassifier.
7. Compared model accuracy for K = 1, 3, 5, and 7.
8. Tested ordinary and boundary cases.

## Accuracy Results

| K Value | Accuracy |
|---|---:|
| 1 | 80% |
| 3 | 100% |
| 5 | 90% |
| 7 | 90% |

**Best K Value: 3**

The model achieved 100% accuracy on the provided test dataset when K = 3.

## Key Learning Outcomes
- Understanding the KNN algorithm.
- Applying Euclidean distance.
- Understanding majority voting.
- Evaluating classification accuracy.
- Learning how the choice of K affects predictions.

## Project Notebook
See `knn_by_hand.ipynb` for the complete implementation, calculations, visualizations, predictions, and results.

---

**Internship:** EdBytes AI & Machine Learning Internship  
**Task:** Task 3 – Nearest Neighbours, by Hand and in Code
