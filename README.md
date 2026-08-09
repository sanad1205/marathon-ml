# marathon-ml

**Marathon ML** is an interactive machine learning web application designed to predict marathon race performance using runner information and race split data. The project combines real-world marathon data, predictive modeling, and an interactive web interface to make machine learning results accessible to users.

## 🌐 Live Website

**Try Marathon ML:**
https://sanad1205.github.io/marathon-ml/

The website allows users to interact directly with the machine learning project by entering runner information and race performance data to generate a predicted marathon finish time.

---

## 🏃 Project Overview

Marathon performance depends on several factors, including pacing, runner demographics, and performance during earlier portions of the race. Marathon ML explores how machine learning can use these factors to estimate a runner's final marathon performance.

The project was developed using results from the **2023 Boston Marathon**, with data representing more than **26,000 runners**.

Rather than limiting the project to offline model training and analysis, Marathon ML extends the work into an interactive website where users can explore the model and generate predictions without needing to run MATLAB or interact directly with the underlying machine learning code.

---

## 🌐 Interactive Web Application

The Marathon ML website serves as the user-facing component of the project.

Users provide information about a runner and their race performance through the website. The application processes those inputs and uses the project's predictive model to estimate the runner's final marathon finish time.

### Prediction Workflow

```text
Runner Information
        ↓
Website Input Form
        ↓
Input Processing
        ↓
Machine Learning Model
        ↓
Finish-Time Prediction
        ↓
Interactive Results
```

This allows the machine learning model to function as an accessible application rather than simply an offline academic experiment.

### Launch the Application

Visit:

**https://sanad1205.github.io/marathon-ml/**

---

## 🤖 Machine Learning Model

The machine learning portion of Marathon ML was originally developed using **MATLAB**.

The project treats marathon finish-time prediction as a supervised regression problem. Historical Boston Marathon results are processed and used to train models that estimate a runner's final net finish time.

Several prediction approaches were explored and compared, including:

* Baseline prediction
* Linear regression
* Neural network regression

The models were evaluated to determine how effectively runner information and race splits could predict final marathon performance.

---

## 📊 Dataset

The project uses race results from the **2023 Boston Marathon**.

The dataset contains approximately **26,598 runners**, providing a large collection of real-world marathon performances for model development, testing, and evaluation.

### Features

Predictive features explored in the project include:

* Runner age group
* Gender
* Half-marathon split time
* Race-performance information

### Target Variable

The primary prediction target is:

```text
Marathon Net Finish Time
```

Net finish time measures the elapsed time between a runner crossing the starting line and crossing the finish line.

---

## 🧠 Importance of Race Splits

One of the most valuable predictors of final marathon performance is a runner's intermediate race performance.

The **half-marathon split** represents the runner's performance through the first 13.1 miles of the marathon. Unlike demographic information alone, this feature provides the model with direct information about the runner's actual race-day pace.

The project demonstrates how incorporating race-progress information can improve the model's ability to estimate final marathon performance.

---

## 📈 Model Evaluation

The regression models were evaluated using several standard machine learning metrics:

### Mean Absolute Error (MAE)

Measures the average absolute difference between the predicted and actual finish times.

```text
MAE = mean(|Actual - Predicted|)
```

### Root Mean Squared Error (RMSE)

Measures prediction error while placing a greater penalty on larger errors.

```text
RMSE = sqrt(mean((Actual - Predicted)²))
```

### R² Score

Measures how much of the variation in marathon finish times can be explained by the model.

### Mean Absolute Percentage Error (MAPE)

Expresses the average prediction error relative to the runner's actual finish time.

Using multiple metrics provides a more complete evaluation of model performance.

---

## 🔄 End-to-End Project

Marathon ML demonstrates the full process of transforming a machine learning concept into an interactive application:

```text
2023 Boston Marathon Data
            ↓
       Data Cleaning
            ↓
     Feature Engineering
            ↓
      Model Training
            ↓
     Model Evaluation
            ↓
   Prediction Algorithm
            ↓
   Interactive Website
            ↓
       User Inputs
            ↓
Predicted Marathon Performance
```

---

## 🛠️ Technologies & Concepts

The project incorporates:

* **MATLAB**
* **Machine Learning**
* **Regression Analysis**
* **Neural Networks**
* **Data Preprocessing**
* **Feature Engineering**
* **Predictive Modeling**
* **Model Evaluation**
* **Web Development**
* **Interactive Data Applications**
* **GitHub Pages**

---

## 🎯 Project Purpose

Marathon ML demonstrates more than simply training a machine learning model.

The project explores the complete workflow of:

**Real-world data → Machine learning → Model evaluation → Interactive application**

By connecting predictive modeling with a web interface, Marathon ML allows users to interact with the results of the project directly and explore how machine learning can be applied to real-world endurance sports performance.

---

## 🔗 Live Demo

**Marathon ML:**
https://sanad1205.github.io/marathon-ml/
