## 🧠 Core Concept — What is Linear Regression?

Linear Regression finds the **best straight line** through your data
and uses that line to predict new values.

**Real World Analogy:**
A real estate agent who has seen 1000 houses naturally *feels* the price
based on size. Linear Regression does the same thing — mathematically.

Concepts Learned:

Supervised Learning
Linear Regression (Slope & Intercept)
Train/Test Split (80/20)
Model Training with .fit()
Prediction with .predict()
Evaluation with MSE and R² Score
Data Visualization with Matplotlib

Libraries Used:

scikit-learn — ML model
pandas — data handling
numpy — array operations
matplotlib — visualization


## 📐 The Formula

```
Price = (Slope × Size) + Intercept
  y   =   (m   ×  X)  +     b
```

| Term | Meaning |
|------|---------|
| Slope (m) | How much price increases per 1 sq ft increase |
| Intercept (b) | Base starting price before size is considered |
| X | Input (what we know — house size) |
| y | Output (what we predict — house price) |

**Example with our values:**
```
Slope     = 0.205
Intercept = 40.21

1600 sq ft house:
Price = (0.205 × 1600) + 40.21
Price = 328 + 40.21
Price = 368.4 lakhs
```

---

## 🔑 Key Concepts

### X and y
- **X** = Input/Feature = what we KNOW = house size
- **y** = Output/Target = what we PREDICT = house price

### Train/Test Split
- We split data into 80% training and 20% testing
- **Why?** So we test the model on data it has NEVER seen
- Like studying 80 exam questions, then testing on 20 new ones
- Testing on training data = cheating = useless results

### Overfitting
- Model memorizes training data perfectly but fails on new data
- Like a student who memorizes answers but doesn't understand concepts
- **Solution:** Always evaluate on test data, never training data

### Residual (Error)
- Gap between actual price and predicted price
- `Residual = Actual - Predicted`
- No model is perfect — small residuals = good model

---

## 📊 Evaluation Metrics

### MSE (Mean Squared Error)
- Measures average error across all predictions
- **Lower = better**
- Formula: average of (actual - predicted)²
- Our result: **13.99** ✅

### R² Score
- Measures how well model understood the pattern
- Scale: 0 to 1 (higher = better)
- R² = 0.98 means model explains 98% of price differences
- Our result: **1.00** 🎯

## ⚠️ Common Mistakes to Avoid

| Mistake | Fix |
|---------|-----|
| `X = df['size_sqft']` | Always use `X = df[['size_sqft']]` (double brackets) |
| Testing on training data | Always predict on `X_test` |
| Skipping the plot | Always visualize data before modeling |
| `np.array([1600])` | Use `pd.DataFrame([[1600]], columns=['size_sqft'])` |

---

## 🗺️ The ML Workflow — Always Follow This

```
1. Load Data
2. Plot & Explore (ALWAYS first!)
3. Prepare X and y
4. Split into Train/Test (80/20)
5. Train model with .fit()
6. Predict with .predict()
7. Evaluate with MSE and R²
8. Predict new values
9. Visualize results
```

---

## 📈 Our Results

| Metric | Value | Meaning |
|--------|-------|---------|
| Slope | 0.205 | Every 100 sq ft → price up 20.5 lakhs |
| Intercept | 40.21 | Base starting price |
| MSE | 13.99 | Very small error ✅ |
| R² Score | 1.00 | Model understood pattern perfectly 🎯 |
| Prediction | 368.4 lakhs | Price for 1600 sq ft house |