## Submission 1 (Experiment 1): Baseline Linear Regression

- **Model:** Linear Regression
- **Features:** property_type, governorate, city, bedrooms, bathrooms, area_sqm (6 columns, one-hot encoded)
- **Cleaning:** dropped empty and constant columns, filled missing bedrooms/bathrooms with the median
- **Fix:** clipped negative predictions to 50 (the lowest rent in train)
- **Validation MAE:** 141.58 (dummy median baseline: 263.00)
- **Kaggle score (MAE):** 142.46
- **Notes:** Validation and Kaggle scores are close, so the validation split is a reliable guide. Linear Regression predicted negative rents for 38 test listings, so other models may handle this better.

## Submission 2 (Experiment 2)Linear Regression on log(rent)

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


## Submission 3 (Experiment 4): Linear Regression with extra columns

- **What changed:** Added `furnished` and `include_w_e` to the features. Blank values were filled with "missing" and treated as their own category. Used OneHotEncoder and ColumnTransformer inside a Pipeline. Same model (Linear Regression) and same log(rent) target as Experiment 2.
- **Why:** EDA showed that median rent differs by furnishing status and by whether water and electricity are included. When I tested each unused column separately, these two lowered the error the most.
- **Validation MAE:** 138.13 (Experiment 2: 139.19)
- **Kaggle score (MAE):** 128.44 (Submission 2: 130)
- **What I learned:** The extra columns gave only a small gain (about 1 BHD on validation). Linear Regression can only draw straight lines, so it may not use these columns fully. 
- | 4 | Linear Regression + furnished, include_w_e | 138.13 | 128.44 |

## Submission 4 (Experiment 5): KNN Regression

- **What changed:** Replaced Linear Regression with KNeighborsRegressor. Same columns as Experiment 4 (including `furnished` and `include_w_e`), same log(rent) target, with StandardScaler added because KNN uses distances. Tried k = 3, 5, 7, 9, 11, 15 and 21 and picked k = 7.
- **Why:** Linear models gave only small gains from extra columns, so I tried a model that does not assume a straight-line relationship. KNN predicts from similar listings.
- **Validation MAE:** 120.73 (Experiment 4: 138.13)
- **Kaggle score (MAE):** 120.71 (Submission 3: 128.44)
- **What I learned:** Changing the model helped much more than changing the columns (about 17 BHD better than Linear Regression). The error was lowest at k = 7 and rose for both smaller and larger k. Validation and Kaggle scores matched closely, so the validation split is reliable.
| 5 | KNN (k = 7), log target | 120.73 | 120.71 |


## Submission 5 (Experiment 6): KNN tuned with GridSearchCV

- **What changed:** Used GridSearchCV (5-fold cross-validation, scored with MAE) to try k = 5, 7, 9, weights uniform/distance and p = 1/2. Best settings: k = 7, p = 1 (Manhattan distance), uniform weights.
- **Why:** To tune the best model so far instead of guessing the settings by hand.
- **Validation MAE:** 120.37 (Experiment 5: 120.73)
- **Kaggle score (MAE):** 120.20 (Submission 4: 120.71)
- **What I learned:** Tuning gave only a very small gain, so KNN was already close to its best with these columns. Further improvement will probably need better data (outliers, features) rather than more tuning.

## Experiment 7: Decision Tree Regressor

- **What changed:** Replaced the earlier models with DecisionTreeRegressor (same one-hot features as Experiments 1 to 3, log(rent) target). Followed the class steps: fit, check feature importances, evaluate, tune max_depth from 1 to 29.
- **Why:** Trees do not assume a straight-line relationship, and a single tree is the building block of Random Forest, which we covered in class.
- **Validation MAE:** 124.07 at max_depth = 29 (max_depth = 4 gave 153.08)
- **Kaggle score:** not submitted, because it is worse than KNN (120.20).
- **What I learned:** Feature importance showed that the tree relies mostly on area (0.69) and bathrooms (0.26). Shallow trees underfit and deep trees overfit, since the training error keeps falling while the validation error flattens.
| 7 | Decision Tree (max_depth = 29), log target | 124.07 | not submitted |


## Submission 6 (Experiment 8): Random Forest Regressor

- **What changed:** Replaced the earlier models with RandomForestRegressor (n_estimators = 100, random_state = 42), using the one-hot features from Experiments 1 to 3 (6 columns) and the log(rent) target. Followed the class steps: instantiate, fit, predict, evaluate, feature importances.
- **Why:** A single deep decision tree overfit (Experiment 7). A Random Forest averages many trees, which reduces overfitting, and it can capture non-linear patterns that Linear Regression cannot.
- **Validation MAE:** 115.93 (train MAE 82.92; best KNN 120.37; best single tree 124.07)
- **Kaggle score (MAE):** 113.66 (Submission 5: 120.20)
- **What I learned:** The forest was the best model so far even with default settings. Area (0.53) and bathrooms (0.22) were the most important features, but importance was spread across more columns than in a single tree. The training MAE is much lower than the validation MAE, so some overfitting remains and tuning could help.
- | 8 | Random Forest (100 trees), log target | 115.93 | 113.66 |


## Submission 7 (Experiment 9): Random Forest + furnished, include_w_e

- **What changed:** Added `furnished` and `include_w_e` to the Random Forest (blank values filled with "missing"). Used OneHotEncoder and ColumnTransformer inside a Pipeline. Same forest as Experiment 8 (100 trees, random_state = 42, log(rent) target).
- **Why:** These two columns helped slightly in the Linear Regression and KNN experiments, and this builds the Pipeline setup that the next experiments reuse.
- **Validation MAE:** 114.57 (Experiment 8: 115.93). Train MAE: 69.31.
- **Kaggle score (MAE):** 113.58 (Submission 6: 113.66)
- **What I learned:** The validation score improved by about 1.4, but Kaggle improved by only 0.08, so the two columns add very little for a Random Forest. The training MAE is far below the validation MAE, so the forest still overfits

| 9 | Random Forest + furnished, include_w_e | 114.57 | 113.58 |

## Submission 8 (Experiment 10): Random Forest + area, location

- **What changed:** Added `area` (204 sub-area names) and `location` (blank values filled with "missing") to the Random Forest from Experiment 9. Same Pipeline setup, 100 trees, random_state = 42, log(rent) target.
- **Why:** City is a coarse location, and rent depends strongly on where a property is. `area` and `location` describe the place more precisely, and my column tests showed them as the biggest single gain.
- **Validation MAE:** 110.72 (Experiment 9: 114.57). Train MAE: 62.65.
- **Kaggle score (MAE):** 108.76 (Submission 7: 113.58)
- **What I learned:** More precise location information gave the biggest improvement from a column change so far (about 4 to 5 BHD on both validation and Kaggle). The forest still overfits (train MAE far below validation MAE)
| 10 | Random Forest + area, location | 110.72 | 108.76 |

## Submission 9 (Experiment 11): Random Forest + coordinates, agency, amenity count

- **What changed:** Added `latitude` and `longitude` (blanks filled with -1 so trees can treat "no coordinates" as its own group), `agency` (blanks filled with "missing") and a new column `amenity_count` (number of items in the amenities text). Same Pipeline, 100 trees, random_state = 42, log(rent) target.
- **Why:** Exact position, the agency's pricing habits and the number of amenities all say something about rent that the earlier columns did not.
- **Validation MAE:** 106.33 (Experiment 10: 110.72). Train MAE: 49.72.
- **Kaggle score (MAE):** 106.06 (Submission 8: 108.76)
- **What I learned:** More informative columns kept helping, and Kaggle agreed with validation. The training MAE (49.72) is far below the validation MAE, so the forest overfits more as columns are added. Next: turn individual amenities into yes/no columns, then tune the forest.
| 11 | Random Forest + coordinates, agency, amenity count | 106.33 | 106.06 |


## Submission 10 (Experiment 12): Random Forest + amenity flags

- **What changed:** Added one 0/1 column for each of the 25 different amenities (1 = the listing has it), on top of all the columns from Experiment 11.
- **Why:** The amenity count only says how many amenities a listing has. The flags tell the model which ones, such as Shared Pool or Security.
- **Validation MAE:** 105.26 (Experiment 11: 106.33). Train MAE: 48.93.
- **Kaggle score (MAE):** 104.47 (Submission 9: 106.06)
- **What I learned:** The gain was small (about 1 BHD on validation, 1.6 on Kaggle), because the amenity count already held most of the information. Next: tune the forest and try Gradient Boosting.
| 12 | Random Forest + amenity flags | 105.26 | 104.47 |

