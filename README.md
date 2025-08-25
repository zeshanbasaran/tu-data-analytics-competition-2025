# Towson University Peer Analysis & Composite Ranking  
*Data Analytics Competition – Spring 2025*  
**Author:** Zeshan Basaran  

---

## 📌 Project Overview
This project compares **Towson University (TU)** to **756 U.S. public institutions** using the **IPEDS 2023 dataset**.  
The goal was to evaluate TU’s **strengths, areas for growth, and peer positioning** using a composite ranking system inspired by frameworks like *U.S. News* and *Princeton Review*.  

Deliverables include:
- 📊 **Jupyter Notebook**: Data wrangling, scoring models, and visualizations  
- 📑 **Summary Report**: [BasaranSummary.pdf](reports/BasaranSummary.pdf)  
- 🎨 **Visualization Deck**: [BasaranVisualization.pdf](reports/BasaranVisualization.pdf)  

---

## 🛠️ Methods

### 1. Five Ranking Models
Each institution was scored across **five weighted models**, then combined into a composite score:

- **Academic** → Graduation rate, retention, Pell graduation outcomes  
- **Affordability** → Net price, grant aid, state appropriations, Pell average  
- **Diversity & Access** → % URM, % International, proxy for first-gen students  
- **Institutional Investment** → Instructional spending, academic support, endowment per FTE  
- **Student Experience** → Student-to-faculty ratio, library usage  

### 2. Standardization
- All metrics scaled using **Z-scores**  
- Missing values imputed with **national averages**  

### 3. Composite Score
- Final ranking = average of all five model ranks  
- Ensures no single factor dominates the outcome  

---

## 🏆 Key Findings

- **Towson University ranks 153rd out of 756** → top **25% nationally**  
- **Strengths**:  
  ✅ High % URM students  
  ✅ Low student-to-faculty ratio  
  ✅ High academic support spending per FTE  
  ✅ Strong first-year retention  
  ✅ Strong state support per student  

- **Growth Opportunities**:  
  ⚠️ Lower instructional/endowment investment per student  
  ⚠️ Lower Pell Grant graduation rate  
  ⚠️ Net price slightly above optimal affordability  

---

## 👥 Aspirant Peer Institutions
Five aspirant peers were identified using a **similarity score model** (Euclidean distance on academic, affordability, diversity, and support metrics).  

| Institution | Composite Rank | Notable Strength |
|-------------|----------------|------------------|
| UNC Greensboro | 61 | Affordability & support for low-income students |
| University at Albany | 69 | Higher per-student instructional investment |
| University of Nevada-Reno | 119 | Strong first-year retention |
| Univ. of Missouri–Kansas City | 123 | High endowment per student |
| San Francisco State Univ. | 128 | Inclusive outcomes for URM & first-gen students |

---

## 📂 Repository Structure

``` text 
tu-data-analytics-competition-2025/
│
├── data/ # Dataset
│ └── Analytics_Comp_2025_IPEDS.xlsx
│
├── notebooks/
│ └── analysis.ipynb # Full Jupyter Notebook
│
├── reports/
│ ├── BasaranSummary.pdf # Written report
│ └── BasaranVisualization.pdf # Visualization slides
│
├── requirements.txt # Python dependencies
└── README.md # Project overview
```

---

## ⚙️ Installation & Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/towson-peer-analysis.git
   cd towson-peer-analysis
   ```

2. Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

3. Run the Jupyter notebook:
    ```bash
    jupyter notebook notebooks/analysis.ipynb
    ```
