# Instagram Fake Account Detection Documentation

## Dataset Sourcing
The dataset used for this project was sourced from: 
[https://github.com/deepd1534/instagram-fake-account-detection](https://github.com/deepd1534/instagram-fake-account-detection)

## Dataset Structure
The dataset contains the following 12 features. The features have been left **as is** for now without any additional feature engineering or transformations.

| Feature Name | Data Type | Description |
| :--- | :--- | :--- |
| `profile pic` | int64 | Indicator if the profile has a picture |
| `nums/length username` | float64 | Ratio of numbers to the total length of the username |
| `fullname words` | int64 | Number of words in the user's full name |
| `nums/length fullname` | float64 | Ratio of numbers to the total length of the full name |
| `name==username` | int64 | Indicator if the name is identical to the username |
| `description length` | int64 | Character length of the profile description/bio |
| `external URL` | int64 | Indicator if the profile has an external URL |
| `private` | int64 | Indicator if the profile is set to private |
| `#posts` | int64 | Total number of posts |
| `#followers` | int64 | Total number of followers |
| `#follows` | int64 | Total number of accounts being followed |
| `fake` | int64 | **Target Variable**: Indicates if the account is fake (1) or real (0) |

## Model Benchmarking Baseline
The following table presents a raw baseline comparison of various machine learning models trained on the dataset. 

> [!NOTE]
> The models have **not** been hyperparameter tuned. These metrics represent a raw baseline comparison using simple configurations to establish initial performance expectations.
> Inference time is the average wall-clock time (ms) for `pipeline.predict(X_test)` including preprocessing, averaged over repeated runs.

| Model | Accuracy | Precision | Recall | F1 Score | Inference Time (ms) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LightGBM** | 0.9417 | 0.9344 | 0.9500 | 0.9421 | 6.031 |
| **XGBoost** | 0.9333 | 0.9194 | 0.9500 | 0.9344 | 6.989 |
| **Random Forest** | 0.9083 | 0.9153 | 0.9000 | 0.9076 | 111.672 |
| **Decision Tree** | 0.8917 | 0.9123 | 0.8667 | 0.8889 | 2.693 |
| **SVM (RBF)** | 0.8917 | 0.9273 | 0.8500 | 0.8870 | 4.416 |
| **Logistic Regression** | 0.8750 | 0.8814 | 0.8667 | 0.8739 | 2.578 |
| **KNN** | 0.8750 | 0.8947 | 0.8500 | 0.8718 | 4.707 |
