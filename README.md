# Order-to-Cash (O2C) Process Automation 🚀

This project simulates and analyzes the **Order-to-Cash (O2C)** business process using synthetic data.  
It demonstrates how **automation rules** and **predictive analytics** can improve efficiency in SAP-style workflows.  

---

## 📌 Project Overview
The O2C process is a critical part of any enterprise: from receiving an order → approving → invoicing → payment collection.  
In this project, we:

1. Generated a synthetic dataset of **1,000 orders** across customer segments.  
2. Modeled the O2C workflow using **BPMN-style diagrams**.  
3. Designed and tested **auto-approval rules** to automate order handling.  
4. Built dashboards for insights (approval rates, payment delays, customer risk).  
5. Developed a **Machine Learning model** to predict whether an order will be delayed.  

---

## 📊 Dataset
- **Orders**: 1,000  
- **Customers**: 200 across Retail, SMB, Enterprise  
- **Features**:
  - `order_value`, `segment`, `risk_score`, `on_time_rate`  
  - `approval_status`, `payment_status`, `payment_delay_days`  

Dataset is synthetic but modeled on real-world O2C dynamics.  

---

## 🛠️ Process Flow
The project models the following O2C workflow:

1. **Customer places order**  
2. **System applies approval rules**  
   - Auto-approved (low risk, small value, good history)  
   - Manual review (high risk, large value)  
   - Blocked (very high risk)  
3. **Invoice generated**  
4. **Customer pays invoice** (on-time or delayed)  

👉 Diagram is saved in `diagrams/o2c_bpmn.png`.  

---

## 📈 Insights
- ~27% of orders auto-approved, rest sent for manual review.  
- Average payment delay: ~2.7 days.  
- VIP customers (high on-time rate) almost never delayed payments.  

---

## 🤖 Machine Learning
We trained a **Logistic Regression model** to predict whether an order will be delayed.  

- **Features**: `order_value`, `risk_score`, `on_time_rate`  
- **Target**: `payment_status` (On-Time vs Delayed)  
- **Outputs**: Classification report, confusion matrix, feature importance  

---

## 🧰 Tech Stack
- **Python** (pandas, numpy, matplotlib, seaborn, scikit-learn)  
- **Graphviz / NetworkX** for BPMN-like diagrams  
- **Jupyter Notebook** for analysis  

---

## 🚀 How to Run this Repo

Follow these steps to set up and run the project locally:

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/O2C-Process-Automation-Project.git
   cd O2C-Process-Automation-Project
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Mac/Linux
   venv\Scripts\activate      # On Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Open the Jupyter Notebook**
   ```bash
   jupyter notebook notebooks/o2c_automation.ipynb
   ```

5. **Run the project steps inside the notebook**
   - Step 1: Explore the dataset (`data/o2c_orders.csv`)  
   - Step 2: Apply/refine automation rules  
   - Step 3: Visualize the O2C process (saved in `diagrams/o2c_bpmn.png`)  
   - Step 4: Generate dashboards & insights (plots saved in `diagrams/`)  
   - Step 5: Train and evaluate ML model  

6. **Explore results**
   - Dataset → `data/o2c_orders.csv`  
   - Process diagrams → `diagrams/`  
   - Analysis & ML results → inside the notebook `notebooks/o2c_automation.ipynb`

---

✅ Repo structure:
```
O2C-Process-Automation-Project/
│
├── data/             # Contains synthetic dataset
│   └── o2c_orders.csv
│
├── diagrams/         # BPMN diagrams and generated visuals
│   └── o2c_bpmn.png
│
├── notebooks/        # Jupyter notebooks with full analysis
│   └── o2c_project.ipynb
│
├── requirements.txt  # Python dependencies
└── README.md         # Project documentation
```

---

## ✨ Future Work
- Build a **Streamlit app** for interactive approval predictions.  
- Extend dataset with **multi-country payments** and **currency effects**.  
- Experiment with **Random Forest / XGBoost models** for better predictions.  

---

## 📧 Author
👤 **Anjali Badlani**  
Master’s Student in Data Science, Germany  
Interested in SAP, Business Process Management & Analytics  
