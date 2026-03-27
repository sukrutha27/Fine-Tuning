# 💰 Financial Information Extraction using Fine-Tuned LLM

## 📌 Overview

This project focuses on building a **fine-tuned Large Language Model (LLM)** to extract **structured financial data (JSON)** from unstructured text related to **finance and banking**.

The model is trained on a custom dataset containing financial statements, banking information, and market-related text, and is deployed locally using **Ollama**.

---

## 🎯 Objectives

* Extract structured financial information from raw text
* Convert unstructured data into machine-readable JSON
* Enable applications in:

  * Financial analysis
  * Banking automation
  * Quantitative research

---

## 📂 Dataset

The dataset consists of **finance & banking-related samples**, including:

* Company earnings reports
* Bank statements
* Financial news
* Product & transaction data

### 📌 Example

```json
{
  "input": "HDFC Bank reported net profit of ₹12,000 crore in FY2023",
  "output": {
    "bank": "HDFC Bank",
    "profit": "₹12,000 crore",
    "year": "FY2023"
  }
}
```

---

## 🛠️ Technologies Used

* Python
* Jupyter Notebook (Google Colab)
* Unsloth (for fine-tuning)
* Hugging Face Transformers
* Ollama (for local model deployment)

---

## ⚙️ Project Workflow

1. **Dataset Preparation**

   * Create structured input-output pairs
   * Ensure clean JSON format

2. **Fine-Tuning**

   * Train model using `Fine_Tuning.ipynb`
   * Optimize for structured output

3. **Model Conversion**

   * Convert trained model → `.gguf` format

4. **Deployment**

   * Run model locally using Ollama

---

## 🚀 How to Run (Simple Steps)

### Step 1: Run Training Notebook

* Open `Fine_Tuning.ipynb` in Google Colab
* Run all cells
* This generates a `.gguf` model file

---

### Step 2: Download Model

* Download:

  * `.gguf` file
  * `Modelfile`

* Place them in the same folder

---

### Step 3: Install Ollama

* Download and install Ollama from official website

---

### Step 4: Create Model in Ollama

Open terminal in project folder:

```bash
ollama create mymodel -f Modelfile
```

---

### Step 5: Run the Model

```bash
ollama run mymodel
```

---

### Step 6: Test the Model

Example:

```text
Extract JSON: SBI reported revenue of ₹50,000 crore
```

---

## 📊 Applications

* Financial document parsing
* Automated report generation
* Banking data extraction
* Quantitative trading pipelines

---

## 🔥 Future Improvements

* Increase dataset size for better accuracy
* Add multi-format inputs (tables, APIs, text)
* Integrate with web applications
* Build API for real-time usage

---

## 🧠 Key Learning Outcomes

* Fine-tuning LLMs
* Structured data extraction
* Local model deployment
* End-to-end AI pipeline development

---

## ⭐ Conclusion

This project demonstrates how fine-tuned LLMs can be effectively used for **financial information extraction**, enabling automation and intelligent data processing in banking and finance domains.

---
