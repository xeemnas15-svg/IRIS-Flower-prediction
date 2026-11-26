# 🌸 Iris Flower Prediction Web Application

## Project Overview

The Iris Flower Prediction project is a Machine Learning application designed to classify Iris flower species based on their physical measurements.

The application uses a trained Machine Learning model to predict the species of an Iris flower based on four input features: sepal length, sepal width, petal length and petal width.

The project combines Data Analysis, Machine Learning and Web Development to create an interactive prediction system using Python and Flask.

## Project Objectives

- Explore and analyse the Iris flower dataset.
- Perform data cleaning and preprocessing.
- Train a Machine Learning classification model.
- Develop a web application for making predictions.
- Deploy the application online for public access.

## Iris Flower Species

The model is designed to classify flowers into three species:

1. Iris Setosa
2. Iris Versicolor
3. Iris Virginica

## Features Used for Prediction

The application uses four numerical input features:

| Feature | Description |
|---|---|
| Sepal Length | Length of the sepal in centimetres |
| Sepal Width | Width of the sepal in centimetres |
| Petal Length | Length of the petal in centimetres |
| Petal Width | Width of the petal in centimetres |

## Technologies Used

The project was developed using the following technologies:

- **Python:** Programming language.
- **Pandas:** Data manipulation and analysis.
- **NumPy:** Numerical computations.
- **Scikit-learn:** Machine Learning model development.
- **Flask:** Web application framework.
- **HTML:** Webpage structure.
- **CSS:** Webpage styling.
- **Gunicorn:** Production WSGI server.
- **Render:** Web application hosting and deployment.

## Machine Learning Workflow

The project follows these major stages:

1. Data Collection: Working with the Iris flower dataset.
2. Data Cleaning: Preparing the dataset for analysis.
3. Exploratory Data Analysis: Understanding the dataset and identifying patterns.
4. Data Preprocessing: Preparing features for model training.
5. Model Training: Training a classification model.
6. Model Evaluation: Assessing the model's predictive performance.
7. Model Deployment: Integrating the trained model into a Flask web application.

## Application Workflow

1. The user opens the Iris Flower Prediction webpage.
2. The user enters the four flower measurements.
3. The information is submitted through the prediction form.
4. Flask receives the input values.
5. The trained Machine Learning model processes the measurements.
6. The application displays the predicted Iris flower species.

## Project Structure

```text
Iris-Flower-Prediction/
│
├── app.py
├── requirements.txt
├── README.md
├── model.pkl
│
├── templates/
│   ├── index.html
│   └── About.html
│
└── static/
    ├── css/
    ├── images/
    └── js/
```

*Note: The project structure may vary depending on the actual implementation.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Iris-Flower-Prediction
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Environment

For Windows:

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Flask Application

```bash
python app.py
```

### 7. Open the Application

Open your browser and visit:

```text
[http://127.0.0.1:5000/](https://iris-flower-prediction-2hub.onrender.com/)
```

## Deployment

The application can be deployed using Render.

Recommended deployment configuration:

**Build Command:**

```bash
pip install -r requirements.txt
```

**Start Command:**

```bash
gunicorn app:app
```

Ensure that the trained model and all required application files are included in the GitHub repository.

## Project Purpose

This project demonstrates the practical application of Machine Learning in solving a classification problem under the SHEBUILD AI FELLOWSHIP. It also demonstrates how a trained model can be integrated into a web application to provide an interactive prediction experience.

## Author

Zainab Muhammad Nasir 

## Acknowledgement

The Iris dataset is a widely used dataset in Machine Learning and statistical classification studies.

---

**Iris Flower Prediction | Machine Learning | Python | Flask**
**SHEBUILD AI FELLOWSHIP**
