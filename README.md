# Iris Flower Classifier: My First ML Model

A beginner machine learning project that predicts the species of an Iris flower from its sepal and petal measurements. Built in Google Colab as part of an AI & Machine Learning internship.

**Author:** Yogeshwaran N

## Dataset

The Iris dataset, loaded with `sklearn.datasets.load_iris`.

- 150 flowers, 50 from each species: setosa, versicolor, virginica
- 4 features (cm): sepal length, sepal width, petal length, petal width

## Method

1. Explored the data with summary statistics and a scatter plot.
2. Split the data 80% training / 20% testing (stratified, `random_state=42`).
3. Built a most-frequent-class baseline.
4. Trained K-Nearest Neighbours (k=5, with feature scaling in a pipeline) and a Decision Tree.
5. Compared test accuracy and confusion matrices.

## Results

| Model | Test accuracy | Mistakes (of 30) |
|---|---|---|
| Baseline | 33.33% | 20 |
| KNN | 93.33% | 2 |
| Decision Tree | 93.33% | 2 |

## Conclusion

KNN and the Decision Tree performed equally well on this test set and far better than the baseline. All their mistakes were between versicolor and virginica. With only 30 test flowers, this result is not enough to say which of the two is better.

## How to Run

**Google Colab**

1. Open [Google Colab](https://colab.research.google.com).
2. Choose **File > Upload notebook** and select `Iris_Flower_Classifier.ipynb`.
3. Choose **Runtime > Restart session and run all**.

**Locally**

```bash
pip install -r requirements.txt
jupyter notebook Iris_Flower_Classifier.ipynb
```
