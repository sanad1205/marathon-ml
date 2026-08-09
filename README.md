# marathon-ml

**Marathon ML** is an interactive machine learning web application designed to predict marathon race performance using runner information and race split data. The project combines marathon performance data, machine learning, and a user-friendly web interface to turn a trained predictive model into an interactive tool.

The machine learning model was developed using data from the **2023 Boston Marathon**, containing results from more than **26,000 runners**. Rather than leaving the model as an offline analysis, the project extends it into a website where users can provide runner-specific inputs and receive a predicted marathon finish time.

---

## 🏃 Project Overview

Marathon performance depends on a combination of factors including pacing, runner demographics, and performance during earlier portions of the race.

This project explores whether machine learning can use these variables to estimate a runner's final marathon performance.

The project consists of two primary components:

1. **Machine Learning Model**
   Historical Boston Marathon data is processed and used to train regression models capable of predicting a runner's final net finish time.

2. **Interactive Website**
   The trained model is incorporated into a web interface that allows users to enter runner information and generate a marathon finish-time prediction without interacting directly with the underlying machine learning code.

---

## 🌐 Website

The Marathon ML website provides an interactive interface for generating marathon performance predictions.

Instead of manually running the machine learning model or modifying code, users can enter information about a runner directly through the website. The application processes those inputs and uses the trained prediction model to estimate the runner's marathon finish time.

### How It Works

The general prediction workflow is:

```text
Runner Information
        ↓
Website Input Form
        ↓
Input Processing
        ↓
Machine Learning Model
        ↓
Predicted Marathon Finish Time
        ↓
Results Displayed to User
```

The website essentially acts as the front end for the machine learning system, making the results of the project accessible through a simple interactive experience.

---

## 🤖 Machine Learning

The predictive portion of the project was developed using **MATLAB**.

The dataset was cleaned and prepared for supervised regression, where the target variable is the runner's final marathon **net finish time**.

Multiple approaches were explored, including:

* Baseline prediction
* Linear regression
* Neural network regression

The models were evaluated to determine how accurately marathon performance could be predicted from information available about the runner and their progress through the race.

---

## 📊 Dataset

The project uses results from the **2023 Boston Marathon**.

The dataset contains approximately **26,598 runners**, providing a large collection of real-world marathon performances for training and evaluating the models.

Relevant information includes runner demographics and race performance data such as intermediate split times.

### Example Features

Features explored in the project include:

* Age group
* Gender
* Half-marathon split time
* Other available race-performance information

### Prediction Target

The primary target is:

```text
Marathon Net Finish Time
```

This represents the amount of time between when a runner crosses the starting line and when they cross the finish line.

---

## 🧠 Why Race Splits Matter

Intermediate race splits provide valuable information about a runner's actual performance during the marathon.

For example, the **half-marathon split** captures how quickly the runner completed the first 13.1 miles of the race. Because it reflects actual race-day pacing rather than only demographic information, it can provide the machine learning model with a strong indication of the runner's eventual finishing time.

The project therefore demonstrates how race-progress information can substantially improve predictive performance.

---

## 📈 Model Evaluation

Regression performance was evaluated using several common machine learning metrics.

### Mean Absolute Error (MAE)

Measures the average absolute difference between predicted and actual finish times.

```text
MAE = mean(|Actual - Predicted|)
```

### Root Mean Squared Error (RMSE)

Places a larger penalty on predictions with large errors.

```text
RMSE = sqrt(mean((Actual - Predicted)²))
```

### R² Score

Measures how much of the variation in marathon finish times is explained by the model.

### Mean Absolute Percentage Error (MAPE)

Expresses prediction error as a percentage of the actual finish time.

Together, these metrics provide a more complete picture of model performance than relying on a single error measurement.

---

## 🔄 End-to-End Architecture

The project demonstrates a complete machine learning workflow:

```text
2023 Boston Marathon Dataset
            ↓
       Data Cleaning
            ↓
     Feature Selection
            ↓
      Model Training
            ↓
     Model Evaluation
            ↓
    Prediction System
            ↓
     Interactive Website
            ↓
        User Inputs
            ↓
Predicted Marathon Finish Time
```

This transforms the project from a traditional machine learning analysis into an interactive application.

---

## 💡 Purpose

The goal of Marathon ML is not simply to train a regression model. The project demonstrates how machine learning can be applied to a real-world sports dataset and then made accessible through an interactive application.

It combines:

* Data analysis
* Feature engineering
* Regression modeling
* Neural networks
* Model evaluation
* MATLAB development
* Web development
* Interactive prediction

The result is a practical demonstration of taking a machine learning idea from historical data and model development to a user-facing application.

---

## 🏁 Example Use Case

A user visiting the website can provide information about a runner and their race performance.

For example:

```text
Runner Information
Age Group: 18–39
Gender: Male
Half-Marathon Split: 1:32:00
```

The website passes the relevant information through the prediction system and returns an estimated final marathon finish time.

```text
Predicted Finish Time
≈ 3:15:XX
```

This allows users to interact directly with the machine learning model rather than viewing only static model results.

---

## 🛠️ Technologies

The project incorporates technologies and concepts including:

* **MATLAB**
* **Machine Learning**
* **Regression Analysis**
* **Neural Networks**
* **Data Preprocessing**
* **Feature Engineering**
* **Model Evaluation**
* **Web Development**
* **Interactive Data Applications**

---

## 🎯 Key Takeaway

**Marathon ML demonstrates how historical race data and machine learning can be transformed into an interactive tool for predicting marathon performance.**

By connecting a trained predictive model with a web interface, the project allows users to explore marathon finish-time predictions through a practical, accessible application rather than interacting directly with the underlying machine learning code.
