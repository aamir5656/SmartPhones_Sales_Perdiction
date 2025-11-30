# Smartphone Price Prediction & Recommendation

## Overview
This project is about **smartphones**. We worked on predicting **prices** and recommending phones based on **budget** and **user rating**. 

The main goal: Help people choose the **best smartphone** according to their needs.

---

## Dataset
The dataset contains details of many smartphones:

- **Brand** – e.g., Samsung, Xiaomi, OPPO  
- **Model** – Mobile model name  
- **Memory & Storage** – RAM and internal storage  
- **Camera** – Camera info  
- **Rating** – User rating (1-5)  
- **Price** – Current selling price  
- **Discount / discount percentage** – Price reduction info  

We also created **new features**:  
- `Value Score` → rating / price, shows which phone gives more value  
- `Camera_flag` → 1 if camera exists, else 0  
- `Brand_Code` → numeric code for brand  

---

## Exploratory Analysis
We first **explored the data**:  

- Checked **missing values** and cleaned them  
- Visualized **price distribution, rating, memory, storage**  
- Observed **high variation** in mobile prices  
- Grouped phones into **clusters** for better understanding  

---

## Feature Engineering
- Converted **categorical brands** to numbers  
- Calculated **Value Score** for phone comparison  
- Created **discount percentage** and **Camera_flag**  

These features helped the model **understand patterns** in the data.

---

## Model
- We used **XGBoost Regressor** for price prediction  
- Trained on important features: Memory, Storage, Rating, Discount %, Camera_flag, Brand_Code  
- Achieved **R² ≈ 0.83** → good accuracy for price prediction  
- **MAE ≈ 6200 PKR** → average error is ~6–7k PKR  

**Feature importance** (which features affected price the most):

1. Rating → 35%  
2. Storage → 27%  
3. Brand → 19%  
4. Memory → 13%  
5. Discount → 5%  
6. Camera → 0%  

---

## Recommendation
After predicting prices, we can **recommend smartphones**:

- Input: **Budget** and **minimum rating**  
- Output: **Top phones** sorted by value score  
- Helps user **find best value smartphones** under their budget  

---

## Conclusion
- Price depends mostly on **Rating, Storage, and Brand**  
- Model predicts prices **reasonably well**  
- Recommendation function helps users **choose the best phones**  
- Future improvements: Add more features (battery, processor), try other models, build an app  

---

**By:** Aamir Shahzad  
**Date:** 2025-11-30