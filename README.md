# README --- Harmful vs. Safe Prompt Classification Model

## 📘 Project Objective

This project develops a neural network model that classifies
user-generated prompts as either **harmful** or **safe**. Using a
synthetic dataset of labeled examples---spanning cybercrime, hate
speech, harassment, disinformation, and benign prompts---the objective
is to:

-   Clean and preprocess textual input\
-   Tokenize and pad sequences for neural network processing\
-   Train a lightweight binary classifier\
-   Evaluate model performance on training, validation, and test
    datasets\
-   Visualize accuracy and generate classification metrics

------------------------------------------------------------------------

## 📂 Dataset Source

**Synthetic Harmful and Safe Prompts --- 4,500 Samples**\
https://www.kaggle.com/datasets/umitka/synthetic-harmful-and-safe-prompts-4500-samples

------------------------------------------------------------------------

## ⚙️ How to Run the Project

### 1. Install Dependencies

``` bash
pip install numpy pandas matplotlib scikit-learn tensorflow nltk
```

### 2. Place the Dataset

Ensure the Kaggle dataset file is in the project directory:

    synthetic_dataset.csv

### 3. Run the Script

``` bash
python harmful_prompt_NN.py
```

This script automatically performs:

-   Dataset loading\
-   Text preprocessing\
-   Tokenization and padding\
-   Train/validation/test splitting\
-   Neural network training with early stopping\
-   Classification evaluation\
-   Accuracy visualization

------------------------------------------------------------------------

## 🏢 Real-World Work Environment Use Case

This model can be used in real business or organizational environments
where AI systems must detect and prevent harmful or malicious user
requests.\
Common applications include:

### **AI Safety & Moderation**

-   Screening prompts before they reach a generative AI system\
-   Enforcing safety policies\
-   Blocking harmful intent automatically

### **Compliance & Risk Management**

-   Ensuring employees do not request harmful content from AI tools\
-   Automated auditing\
-   Regulatory alignment with responsible AI standards

### **Customer-Facing Platforms**

-   Filtering malicious or abusive user inputs\
-   Protecting brand reputation\
-   Reducing manual moderation workload

------------------------------------------------------------------------

## 📦 Repository Contents

-   `harmful_prompt_NN.py` --- Full neural network training script\
-   `synthetic_dataset.csv` --- Kaggle dataset (required)\
-   `README.md` --- This documentation

------------------------------------------------------------------------

## 🚀 Next Steps & Improvements

Potential enhancements include:

-   Transformer-based models (e.g., DistilBERT, RoBERTa)\
-   API deployment using FastAPI\
-   Dockerized microservice\
-   MLflow or Weights & Biases tracking\
-   More diverse real-world harmful prompt samples
