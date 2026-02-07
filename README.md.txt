# Support Ticket Classification & Prioritization using Machine Learning

## Project Overview
This project was developed as part of a Machine Learning Internship Task (Task 2).
The main objective of this project is to build an NLP-based machine learning model that can automatically classify IT support tickets into appropriate categories and also predict their priority level.

Support ticket classification helps organizations improve customer service, reduce response time, and automate ticket routing.



## Objectives
- Analyze IT service support ticket dataset
- Perform text preprocessing and feature extraction
- Build a machine learning model for ticket category classification
- Predict ticket priority levels (High / Medium / Low)
- Test the model on new unseen support ticket messages



## Dataset Description
The dataset contains IT service support ticket information with the following columns:

- Document: Ticket text or issue description  
- Topic_group: Ticket category label (Hardware, Software, Network, etc.)

Example Ticket:

- "VPN is not connecting urgently"  
Category → Network  
Priority → High  

---

## Tools & Technologies Used

### Programming Language
- Python

### Development Environment
- Jupyter Notebook

### Libraries Used
- Pandas (Data handling and analysis)
- NumPy (Numerical computations)
- Scikit-learn (Machine learning model building)
- Matplotlib (Visualization)



## Machine Learning Approach

### Text Feature Extraction
- TF-IDF Vectorization was used to convert ticket text into numerical features.

### Models Used
- Logistic Regression for ticket category classification
- Logistic Regression for priority prediction



## Priority Prediction
Since the dataset does not contain explicit priority labels, priority levels were generated using rule-based keyword detection:

- High → urgent, asap, immediately  
- Medium → delay, soon, pending  
- Low → normal requests  

---

## Project Output

The model predicts:

- Ticket Category (Hardware / Software / Network / Security etc.)
- Ticket Priority (High / Medium / Low)

Sample Output:

```text
Ticket: My internet is down urgently fix it ASAP
Predicted Category: Hardware
Predicted Priority: High