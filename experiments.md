## Submission 1: Baseline Linear Regression

- **Model:** Linear Regression
- **Features:** property_type, governorate, city, bedrooms, bathrooms, area_sqm (6 columns, one-hot encoded)
- **Cleaning:** dropped empty and constant columns, filled missing bedrooms/bathrooms with the median
- **Fix:** clipped negative predictions to 50 (the lowest rent in train)
- **Validation MAE:** 141.58 (dummy median baseline: 263.00)
- **Kaggle score (MAE):** 142.46
- **Notes:** Validation and Kaggle scores are close, so the validation split is a reliable guide. Linear Regression predicted negative rents for 38 test listings, so other models may handle this better.

## Submission 2: Linear Regression on log(rent)

- **What changed:** Trained the model on log1p(rent) instead of rent, then converted predictions back to BHD with expm1. Same 6 features and same model as Submission 1.
- **Why:** Rent is right-skewed (median 450, max 25,000), and a few expensive listings pull a straight-line model away from typical ones. Log transformation was covered in class.
- **Validation MAE:** 139.19 (Submission 1: 141.58)
- **Kaggle score (MAE):** 130 (Submission 1: 142.46)
- **What I learned:** The log transform helped on both validation and Kaggle, though it improved more on Kaggle than on validation. It also fixed the negative predictions, because converting back with expm1 can never give a negative rent (lowest prediction: 125.56).

## Experiment 3: Ridge Regression with scaling (log target)

- **What changed:** Added StandardScaler and replaced Linear Regression with Ridge (default alpha), inside a Pipeline. Same 6 features and the same log(rent) target as Experiment 2.
- **Why:** Ridge adds a penalty that can reduce overfitting, and scaling is recommended before regularized models (covered in class).
- **Validation MAE:** 139.19 (Experiment 2: 139.19)
- **Kaggle score:** not submitted, because predictions are almost identical to Submission 2.
- **What I learned:** Ridge made no real difference. With only 6 features and about 22,000 rows, the model was not overfitting, so regularization has little to fix. Bigger gains will probably need better features rather than a different linear model.
(| 3 | Ridge with scaling (log target) | 139.19 | not submitted |)
