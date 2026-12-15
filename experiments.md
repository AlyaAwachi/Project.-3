## Submission 1: Baseline Linear Regression

- **Model:** Linear Regression
- **Features:** property_type, governorate, city, bedrooms, bathrooms, area_sqm (6 columns, one-hot encoded)
- **Cleaning:** dropped empty and constant columns, filled missing bedrooms/bathrooms with the median
- **Fix:** clipped negative predictions to 50 (the lowest rent in train)
- **Validation MAE:** 141.58 (dummy median baseline: 263.00)
- **Kaggle score (MAE):** 142.46
- **Notes:** Validation and Kaggle scores are close, so the validation split is a reliable guide. Linear Regression predicted negative rents for 38 test listings, so other models may handle this better.
