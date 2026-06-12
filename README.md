# 🚢 Titanic Survival Prediction – Data Cleaning Project

## 📖 Project Overview

This project is part of the **Machine Learning & AI Course (Week 1: ML Fundamentals + Data Preprocessing)**. The objective is to preprocess the Titanic dataset by cleaning missing values, encoding categorical features, visualizing data distributions, and generating a cleaned dataset ready for Machine Learning.

---

## 📂 Dataset

- 📌 **Dataset:** Titanic Dataset
- 🌐 **Source:** Kaggle Titanic Competition
- 📄 **File Used:** `Titanic.csv`

---

## 🎯 Objectives

✅ Load and explore the dataset using Pandas

✅ Summarize dataset information and statistics

✅ Handle missing values using Mean and Median Imputation

✅ Encode categorical variables using:
- 🔤 Label Encoding
- 🏷️ One-Hot Encoding

✅ Visualize passenger age distribution

✅ Export the cleaned dataset as a new CSV file

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| 🐍 Python | Programming Language |
| 🐼 Pandas | Data Manipulation |
| 🔢 NumPy | Numerical Computing |
| 📊 Matplotlib | Data Visualization |
| 📈 Seaborn | Statistical Visualization |
| 🤖 Scikit-Learn | Data Preprocessing |
| 📓 Jupyter Notebook | Development Environment |

---

## 🔄 Project Workflow

### 🔍 1. Data Exploration

- 📥 Loaded the Titanic dataset using Pandas
- 📋 Examined dataset structure using:
  - `df.info()`
  - `df.describe()`
  - `df.isnull().sum()`

---

### 🧹 2. Missing Value Handling

#### 📌 Mean Imputation

Filled missing values in the `Age` column using the mean value.

#### 📌 Median Imputation

Filled missing values in the `Age` column using the median value.

#### 🗑️ Additional Cleaning

- Filled missing values in the `Embarked` column using the most frequent value.
- Removed the `Cabin` column due to excessive missing values.

---

### 🔐 3. Feature Encoding

#### 🔤 Label Encoding

Encoded the `Sex` column:

| Original Value | Encoded Value |
|---------------|--------------|
| 👩 Female | 0 |
| 👨 Male | 1 |

#### 🏷️ One-Hot Encoding

Converted the `Embarked` column into binary features:

- 🚢 Embarked_Q
- 🚢 Embarked_S

---

### 📊 4. Data Visualization

Generated a histogram with KDE (Kernel Density Estimation) to analyze the age distribution of Titanic passengers.

📈 **Visualization Includes:**
- Age Histogram
- Density Curve (KDE)
- Passenger Age Analysis

---

### 💾 5. Export Cleaned Dataset

Saved the processed dataset as:

```text
Titanic_Cleaned.csv
```

---

## 📁 Project Structure

```text
Titanic-Data-Cleaning-Project/
│
├── 📄 Titanic.csv
├── 📄 Titanic_Cleaned.csv
├── 📓 Titanic_Data_Cleaning.ipynb
├── 📘 README.md
└── 📋 requirements.txt
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/Titanic-Data-Cleaning-Project.git
```

### 2️⃣ Navigate to Project Directory

```bash
cd Titanic-Data-Cleaning-Project
```

### 3️⃣ Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## ▶️ Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open and run:

```text
Titanic_Data_Cleaning.ipynb
```

---

## 📤 Output

After execution, the project generates:

✅ Cleaned dataset (`Titanic_Cleaned.csv`)

✅ Age distribution visualization

✅ Encoded and preprocessed dataset

✅ Machine Learning-ready dataset

---

## 🎓 Learning Outcomes

By completing this project, you will learn:

- 🧹 Data Cleaning Techniques
- 📊 Exploratory Data Analysis (EDA)
- 🔍 Missing Value Handling
- 📌 Mean & Median Imputation
- 🔤 Label Encoding
- 🏷️ One-Hot Encoding
- 📈 Data Visualization
- 🤖 Machine Learning Data Preparation

---

## 🚀 Future Improvements

- 📉 Outlier Detection
- ⚖️ Feature Scaling
- 🎯 Feature Selection
- 🤖 Machine Learning Model Training
- 📊 Model Evaluation
- 🚢 Titanic Survival Prediction

---

## 👨‍💻 Author

### Subhankar Nandi

🎓 B.Tech CSE (AI & ML)

🤖 Machine Learning Enthusiast

💻 Aspiring AI Engineer

🔗 GitHub: https://github.com/your-github-username

---

## 📜 License

📚 This project is created for educational and learning purposes.

---

## ⭐ Support

If you found this project useful:

🌟 Star the repository

🍴 Fork the project

📢 Share with others

Happy Learning! 🚀
