Disease Prediction System Using Fuzzy Logic

A Clinical Decision Support System (CDSS) that utilizes a Fuzzy Inference System (FIS) to predict the risk of heart disease. Unlike traditional "crisp" logic systems that struggle with vague symptoms, this project models medical uncertainty using linguistic variables and a weighted rule base to provide interpretable, accurate risk assessments.

Project Overview

Medical diagnosis is rarely black and white. Patients often describe symptoms in vague terms like "mild fever" or "moderate pain." Traditional binary logic (0 or 1) fails to capture these nuances.

This project solves that problem by implementing a Fuzzy Logic engine in PHP. It transforms subjective patient inputs into fuzzy sets, applies a database-driven rule base, and uses centroid defuzzification to output a precise risk percentage.

Key Features

Fuzzy Inference Engine: A custom-built 4-step pipeline (Fuzzification $\rightarrow$ Inference $\rightarrow$ Aggregation $\rightarrow$ Defuzzification).

Two-Sided User Portal:

Patient Portal: Secure login, intuitive symptom selection (using linguistic variables), and instant risk prediction.

Doctor Dashboard: Admin interface to view patient history and manage the knowledge base.

Database-Driven Rule Base: Rules are stored in a MySQL database (mapping table), making the system maintainable and scalable without changing the code.

Explainable AI: The system's logic is transparent, allowing medical experts to understand why a specific risk score was calculated.

 Tech Stack

Frontend: HTML5, CSS3, JavaScript (jQuery), Bootstrap

Backend: PHP

Database: MySQL

Dataset: Cleveland Heart Disease Dataset (14 attributes)

How It Works (The AI Logic)

The core intelligence resides in php/evaluate.php. The process follows these four steps:

Fuzzification:
User inputs (e.g., Age: 55, Cholesterol: 210) are mapped to linguistic variables (e.g., "Middle-aged", "High Cholesterol") using membership functions defined in the database.

Rule Evaluation (Inference):
The system queries the mapping table for rules matching the fuzzified inputs.

Example Rule: IF Chest Pain is Atypical THEN Risk is Maybe (Weight: 0.4)

Aggregation:
The weights of all triggered rules are aggregated into three output fuzzy sets: Yes (High Risk), Maybe (Moderate Risk), and No (Low Risk).

Defuzzification (Centroid Method):
The system calculates the Center of Gravity (Centroid) of the aggregated fuzzy shape to produce a single, crisp percentage score.

// Centroid Calculation Logic from evaluate.php
$ci = $num / (100 * $denom);
$final_risk_percentage = ($ci * 100) / $cy;


📂 Project Structure

DISEASE-PREDICTION-USING-FUZZY-LOGIC/
├── bootstrap/          # CSS framework files
├── css/                # Custom styles (basic style.css)
├── csv/                # Dataset (heart_disease_all14.csv)
├── font-awesome/       # Icons
├── html/               # Frontend templates
├── img/                # Application images
├── js/                 # Frontend logic (add_disease.js, result.js, user_form.js)
├── php/                # Core Backend Logic
│   ├── evaluate.php    # MAIN FUZZY LOGIC ENGINE
│   ├── db.php          # Database connection
│   ├── login.php       # Authentication
│   ├── doctorlogin.php # Doctor auth
│   └── ...             # Other helper scripts
├── diseasedb_6.sql     # Database Schema
└── README.md           # Project Documentation


Installation & Setup

Prerequisites:

Install XAMPP or WAMP server (for PHP & MySQL).

Database Setup:

Open phpMyAdmin (usually http://localhost/phpmyadmin).

Create a new database named diseasedb.

Import the diseasedb_6.sql file located in the root directory.

Project Configuration:

Copy the project folder to your web server's root directory (e.g., C:/xampp/htdocs/).

Configure the database connection in php/dp.php (or db.php) if your MySQL credentials differ from the default (root, empty password).

Run the Application:

Open your browser and navigate to http://localhost/DISEASE-PREDICTION-USING-FUZZY-LOGIC/.

📊 Dataset

This project uses the Cleveland Heart Disease Dataset from the UCI Machine Learning Repository. It utilizes 14 key attributes including:

age: Age in years

sex: (1 = male; 0 = female)

cp: Chest pain type (Typical, Atypical, Non-anginal, Asymptomatic)

trestbps: Resting blood pressure

chol: Serum cholesterol in mg/dl

fbs: Fasting blood sugar > 120 mg/dl

restecg: Resting electrocardiographic results

thalach: Maximum heart rate achieved

exang: Exercise induced angina

oldpeak: ST depression induced by exercise relative to rest

slope: The slope of the peak exercise ST segment

ca: Number of major vessels (0-3) colored by flourosopy

thal: 3 = normal; 6 = fixed defect; 7 = reversible defect

This project was developed as part of a research initiative to improve the interpretability of AI in healthcare.

