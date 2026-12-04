# Clinical Risk Assessment Tool

A command-line Python application that takes basic patient information, classifies BMI, blood pressure and smoking status, and combines them into a simple, transparent risk score. Records are saved to a CSV file. Built as my final project for Harvard's CS50's Introduction to Programming with Python (CS50P).

> **Educational project only.** The risk score is a simplified, project-defined model. It has not been clinically validated and must not be used for diagnosis, treatment decisions or real clinical risk assessment.

## Features

- Patient data entry with input validation and re-prompting after invalid values
- BMI calculation and categorization
- Blood pressure parsing (e.g. `145/95`) and categorization
- Smoking status classification
- Point-based risk score and overall risk category
- Patient records saved to CSV and displayed as a table (`tabulate`)
- Scoring logic kept in its own module and covered by `pytest` tests

## Example

Input:

```
Name: John
Age: 45
Gender: Male
Blood pressure: 145/95
Height (m): 1.75
Weight (kg): 90
Smoking status: YES
```

Result:

| Component      | Result             | Points |
|----------------|--------------------|-------:|
| BMI            | 29.39 (Overweight) | 1      |
| Blood pressure | 145/95 (Stage 2)   | 3      |
| Smoking        | Smoker             | 1      |
| **Total**      |                    | **5**  |
| **Risk**       | **High risk**      |        |

## How it works

```
Input → Validation → Classification → Scoring → Risk category → CSV storage → Display
```

## Scoring model

The model is deliberately simple so every point can be traced.

| BMI category  | Points |
|---------------|-------:|
| Normal weight | 0      |
| Overweight    | 1      |
| Obese         | 2      |

Underweight is recorded as a category but currently adds 0 points.

| Blood pressure category | Points |
|-------------------------|-------:|
| Normal                  | 0      |
| Elevated                | 1      |
| Stage 1                 | 2      |
| Stage 2                 | 3      |
| Crisis                  | 4      |

| Smoking    | Points |
|------------|-------:|
| Non-smoker | 0      |
| Smoker     | 1      |

| Total points | Risk category  |
|--------------|----------------|
| 0–1          | Low risk       |
| 2–3          | Moderate risk  |
| 4–5          | High risk      |
| 6+           | Very high risk |

## Project structure

```
clinical-risk-assessment/
├── project.py                  # input, validation, classification, CSV storage, display
├── scores.py                   # category → points and total → risk category
├── test_project.py             # pytest tests
├── sample_patient_record.csv   # example output with fictional patients
├── requirements.txt
└── README.md
```

## Installation and usage

```
git clone https://github.com/Saba-bagdavadze/clinical-risk-assessment.git
cd clinical-risk-assessment
pip install -r requirements.txt
python project.py
```

The application prompts for patient information, prints the assessment and appends the record to `patient_record.csv`. That file is created locally and is excluded from the repository by `.gitignore`. See `sample_patient_record.csv` for an example with fictional data.

## Testing

```
pytest
```

The tests cover BMI, blood pressure and smoking classification, the scoring for each, the overall risk categories, blood pressure parsing, invalid input and re-prompting after invalid values.

## Limitations

This project does not use a validated clinical risk calculator, machine learning, EHR integration or FHIR. It does not diagnose, recommend treatment or predict individual outcomes. Its purpose is to practise Python on a healthcare problem, with clear and testable rules.

## Data and privacy

Use only fictional data. Never commit real patient information to a public repository.
