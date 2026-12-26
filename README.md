# Bahrain Rental Price Prediction – Project 3

## Project overview
This project is my entry in the Kaggle competition [Bahrain Real Estate Rental Price Prediction Challenge](https://www.kaggle.com/competitions/bahrain-real-estate-rental-price-prediction-challenge).

**Goal:** predict the monthly rent (in BHD) of residential properties in Bahrain from listing data such as location, size, number of rooms and amenities.

**Evaluation metric:** Mean Absolute Error (MAE), the average number of BHD the prediction is off by. Lower is better.

**Final result:** I improved the Kaggle score from **142.46** (first baseline) to **104.47** (Random Forest with location and amenity features).

## Data
- `train.csv`: 27,763 listings with 37 columns, including the target `rent`
- `test.csv`: 6,941 listings with no `rent`
- `sample_submission.csv`: the required format (`Property_id`, `rent`)

The data files are not included in this repository. They can be downloaded from the competition page.

## Repository structure
```
├── README.md
├── experiments.md          # log of every experiment, in order
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_model_building.ipynb
│   └── 00_backup_all_in_one.ipynb   # my first version, before I split it up
└── submissions/            # the CSV files I uploaded to Kaggle
```
Run the notebooks in order. Notebook 01 saves `train_cleaned.csv` and `test_cleaned.csv`, which notebooks 02 and 03 load.

## Approach

### 1. Data cleaning (`01_data_cleaning.ipynb`)
- Dropped 4 columns that were completely empty (`price_per_sqm`, `down_payment`, `completion_status`, `floor_plans`).
- Dropped 4 columns with a single value in every row (`offer`, `period`, `is_verified`, `is_exclusive`).
- Filled the few missing `bedrooms` and `bathrooms` with the median from train (used for test too).
- About 54% of listings are missing a whole block of columns (coordinates, description, agent info), so I did not drop rows with missing values.

### 2. Exploratory data analysis (`02_eda.ipynb`)
- Rent is heavily right-skewed (median 450 BHD, maximum 25,000). A log transform reduces the skewness from about 13.2 to 0.4.
- Rent depends on the governorate (Northern is the most expensive, Central the cheapest) and on property type (villas cost more than twice as much as apartments).
- Area, bathrooms and bedrooms are positively correlated with rent.
- There are suspicious values, such as areas under 20 sqm and a few rents over 5,000 BHD.

### 3. Modeling (`03_model_building.ipynb`)
I started from a simple baseline and changed one thing at a time, using the validation set (20% of train) to compare experiments. All models after the first train on log(rent), and predictions are converted back to BHD. The full reasoning for each experiment is in `experiments.md`.

## Results

| # | Experiment | Validation MAE | Kaggle score |
|---|---|---|---|
| 1 | Linear Regression (6 columns) | 141.58 | 142.46 |
| 2 | Linear Regression on log(rent) | 139.19 | ~130 [check the exact score] |
| 3 | Ridge with scaling | 139.19 | not submitted |
| 4 | Linear Regression + `furnished`, `include_w_e` | 138.13 | 128.44 |
| 5 | KNN (k = 7) | 120.73 | 120.71 |
| 6 | KNN tuned with GridSearchCV | 120.37 | 120.20 |
| 7 | Decision Tree (max_depth = 29) | 124.07 | not submitted |
| 8 | Random Forest (6 columns) | 115.93 | 113.66 |
| 9 | Random Forest + `furnished`, `include_w_e` | 114.57 | 113.58 |
| 10 | Random Forest + `area`, `location` | 110.72 | 108.76 |
| 11 | Random Forest + coordinates, agency, amenity count | 106.33 | 106.06 |
| 12 | Random Forest + 25 amenity flags | 105.26 | **104.47** |

## Key findings
- **The log transform helped.** Training on log(rent) fixed the skew and also made negative predictions impossible.
- **Regularization did not help.** Ridge gave the same score as plain Linear Regression, because the model was not overfitting with only 6 columns.
- **The model type mattered a lot.** KNN and the tree-based models beat the linear models by a wide margin, because rent does not depend on the columns in a straight line.
- **Location information gave the biggest gains.** Adding the precise `area` and `location` columns improved the score by about 5 BHD.
- **Validation matched Kaggle.** The validation MAE was usually within 1 to 3 BHD of the Kaggle score, so the validation split was a reliable guide.
- **Extra columns can have limits.** Some columns, such as `plot_size_sqm`, did not help in my tests.

## Ideas I did not complete
- Tune the Random Forest (`max_features`, `n_estimators`, `max_depth`) with GridSearchCV.
- Try Gradient Boosting on the final set of columns.
- Use the text in `title` and `description`.
- Handle outliers in area and rent.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn.

## Author
[Your name], Machine Learning course, Project 3
