# 🏠 Airbnb Price Prediction

This project focuses on predicting Airbnb listing prices across multiple U.S. cities using machine learning models.  
Through exploratory data analysis (EDA), feature engineering, and model evaluation, we explore both **within-city** and **cross-city** price prediction performance.

---

## 📘 Overview

The goal of this project is to:
- Analyze Airbnb listing data for several U.S. cities  
- Clean and preprocess complex text and numeric data  
- Engineer meaningful features (e.g., property type, room type, amenities)  
- Build regression models to predict nightly listing prices  
- Evaluate **model transferability** between different cities  

---

## 🗂️ Dataset

Raw Airbnb data is collected for four U.S. cities:

| City | File | Records |
|------|------|----------|
| Chicago | `./data/chicago-listing-raw.csv` | 8,604 |

Each dataset includes features such as:
- Price  
- Property type and room type  
- Amenities  
- Host details  
- Availability and review scores  

---

## 🧹 Data Preprocessing

Data preparation is performed by the function `processData()`:
- Cleans and normalizes price values  
- Removes outliers (top and bottom 2%)  
- Fills missing values for bedrooms, bathrooms, and beds

---

## 🧰 Technologies Used

- **Python 3.10+**
- **Pandas**, **NumPy**
- **Matplotlib**, **Seaborn**
- **scikit-learn**
- **tqdm**

---

## 📑 Project Structure

```
airbnb-price-prediction/
│
├── data/
│   ├── chicago-listing-raw.csv
│
├── preprocessing.ipynb
│
├── README.md
```
---

## 🧑‍💻 Author

**Sabin Ghimire**

---
