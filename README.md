# Machine Learning Fairness in Insurance Pricing

**Measuring and Mitigating Gender Bias in Insurance Cost Prediction**

A research project investigating algorithmic fairness in insurance pricing models, with a focus on gender bias detection and mitigation strategies.

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Findings](#key-findings)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Fairness Metrics](#fairness-metrics)
- [Mitigation Strategies](#mitigation-strategies)
- [Results](#results)
- [Repository Structure](#repository-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Technologies Used](#technologies-used)
- [Team](#team)
- [Acknowledgments](#acknowledgments)
- [License](#license)

---

## 🎯 Overview

This project addresses a critical question in AI ethics: **How do we build fair systems when standard fairness metrics suggest everything is acceptable, yet meaningful disparities still exist?**

Using a dataset of 1,338 insurance records, we uncovered a **hidden gender bias** where males were charged 11% more ($1,387 on average) than females. Through rigorous statistical analysis, we identified that **smoking rate differences** (23.5% male vs. 17.4% female) were the primary confounding factor driving this disparity.

We developed and evaluated **three distinct bias mitigation strategies** to create more equitable pricing models while maintaining revenue neutrality—a critical real-world constraint.

### Research Questions

1. How does age affect insurance costs?
2. Is there unequal distribution of spending between men and women?
3. How does BMI affect insurance pricing?
4. What role does region play in determining costs?
5. Are there correlations between demographic variables?
6. Does this system perpetuate structural inequalities?

---

## 🔍 Key Findings

### Primary Discovery
- **Males charged 11.04% more** than females ($13,956.75 vs. $12,569.58)
- **Statistical significance:** p-value = 0.036, Cohen's d = 0.1147
- **Root cause:** Smoking rate disparity (6.1% higher in males)

### Regional Structural Inequalities
The **Southeast region** exhibited compounding disparities:
- **66.76% obesity rate** (vs. 44-45% in other regions)
- **Highest average BMI:** 33.36 (vs. 29.17-30.60)
- **Highest smoking rates:** ~25%
- **Result:** Southeast smokers faced the highest insurance costs

### Surprising Baseline Fairness
Standard fairness metrics showed the dataset was **already remarkably fair**:
- **Disparate Impact Ratio:** 0.994 (within 0.8-1.25 fair range)
- **Demographic Parity:** 0.003 (below 0.10 threshold)
- **Yet meaningful pricing differences persisted**, demonstrating that "fair by the numbers" isn't always fair for people

---

## 📊 Dataset

**Source:** Medical Cost Personal Dataset  
**Size:** 1,338 individual insurance records  
**Time Period:** 2010-2020  
**Variables:**
- `age`: Integer (18-64 years)
- `sex`: Binary (male/female)
- `bmi`: Float (15.96-53.13)
- `children`: Integer (0-5 dependents)
- `smoker`: Binary (yes/no)
- `region`: Categorical (northeast, northwest, southeast, southwest)
- `charges`: Float (annual insurance charges in USD)

**Data Quality:**
- ✅ No missing values
- ✅ All variables within expected ranges
- ✅ Appropriate data types for all columns

---

## 🔬 Methodology

### Phase 1: Statistical Analysis
Conducted comprehensive exploratory data analysis including:
- **Descriptive statistics** by demographic groups
- **Correlation analysis** between all variables
- **Hypothesis testing:** t-tests, ANOVA, chi-square tests
- **Effect size measurements:** Cohen's d
- **Stratified analysis** by smoking status and other confounders

### Phase 2: Fairness Metrics Development
Implemented three standardized fairness metrics:

1. **Charge Ratio** = Male Avg Charge ÷ Female Avg Charge
   - Fair range: 0.8-1.25
   - Baseline: 1.1104

2. **Disparate Impact Ratio** = (Male High-Charge Rate) ÷ (Female High-Charge Rate)
   - Fair range: 0.8-1.25
   - Baseline: 0.994 ✅

3. **Demographic Parity Difference** = |Male High % - Female High %|
   - Fair threshold: < 0.10
   - Baseline: 0.003 ✅

### Phase 3: Mitigation Strategy Design
Created three distinct approaches to reduce gender bias while maintaining actuarial accuracy and revenue neutrality.

---

## ⚖️ Fairness Metrics

We employed multiple fairness definitions to comprehensively assess bias:

### Fairness Frameworks Applied
1. **Representational Harm** - Gender assumptions in social hierarchies
2. **Stereotyping Social Groups** - Historical bias in risk assessment
3. **Interpersonal Harm** - System impacts on individuals' lives
4. **Alienation and Social Harm** - Amplification of pre-existing inequalities

### Statistical Tests Performed
- Independent samples t-test
- Mann-Whitney U test (non-parametric)
- Chi-square tests (categorical associations)
- ANOVA (multi-group comparisons)
- Linear regression modeling
- Shapiro-Wilk test (normality assessment)

---

## 🛠️ Mitigation Strategies

### Strategy 1: Confound Control & Adjustment
**Approach:** Build gender-neutral pricing model

**Implementation:**
- Linear regression excluding gender as predictor
- Independent variables: age, BMI, children, smoking status, region
- Applied model predictions as "fair pricing"
- Revenue-neutral scaling factor

**Result:** Minimal improvement in charge ratio (remained ~1.11)

---

### Strategy 2: Reweighting
**Approach:** Adjust high-cost gender toward fairness threshold

**Implementation:**
- Calculated 75th percentile separately by gender
- Applied reweighting factor to male charges above median
- Revenue-neutral scaling

**Result:** Nearly identical to baseline (not visualized in final report)

---

### Strategy 3: Equalization Within Risk Strata ⭐ **MOST SUCCESSFUL**
**Approach:** Reduce disparities within smoker/non-smoker groups

**Implementation:**
1. Segmented dataset by smoking status
2. Calculated mean charges per gender within each segment
3. Adjusted higher-cost gender toward segment mean
4. Applied revenue-neutral scaling

**Baseline Segment Means:**
- Male smokers: $33,042.01
- Female smokers: $30,679.00
- Male non-smokers: $8,087.20
- Female non-smokers: $8,762.30

**After Equalization:**
- Target smoker mean: $31,860.50
- Target non-smoker mean: $8,424.75
- Male average: $13,971.97
- Female average: $12,554.04

**Outcome:** Achieved more balanced distribution with increased overlap in middle-range charges while maintaining legitimate risk-based pricing for smoking status.

---

## 📈 Results

### Visualization Highlights

Our analysis produced **9 comprehensive visualizations**:

1. **BMI Distribution by Region** - Box plot revealing Southeast obesity crisis
2. **BMI & Charges Trends by Age** - Exponential relationship visualization
3. **Charges by BMI & Smoking Status** - Smoking multiplier effect
4. **Charges by BMI & Gender** - Gender crossover at overweight threshold
5. **Charges by Children & Gender** - Bell curve peaking at 3 children
6. **Regional Charges by Smoking** - Southeast smoker premium illustrated
7. **Charges by Age Group** - Linear age-cost relationship
8. **Gender Smoking Rates** - 23.5% male vs. 17.4% female comparison
9. **Regional BMI & Smoking Disparities** - Dual visualization showing Southeast leads both metrics

### Key Insights

**What Made This Work Unique:**
- Standard fairness metrics showed dataset was "fair" (DI ratio: 0.994, DP: 0.003)
- Yet **meaningful disparities still existed**, proving that "fair by the numbers" ≠ fair for people
- Successfully distinguished between:
  - Legitimate actuarial differences (smoking, age, BMI)
  - Direct gender effects ($131.31 gender coefficient)
  - Structural inequalities (regional health disparities)

**Real-World Constraints:**
- Maintained **revenue neutrality** (total charges unchanged)
- Preserved **risk-based pricing** for smoking status
- Created **implementable solutions** rather than purely academic exercises

---

## 📁 Repository Structure

```
├── Analysis_One.ipynb                    # Initial exploratory data analysis
├── Analysis_Two.ipynb                    # Extended statistical testing
├── Correlation_Analysis.ipynb            # Variable correlation studies
├── Data_Visualization.ipynb              # Comprehensive visualization suite
├── Gender_Bias_Mitigation.ipynb          # Main bias mitigation implementation
├── Insurance_Analyzer.ipynb              # Primary statistical analysis
├── insurance.csv                         # Dataset (1,338 records)
├── ML_Fairness_Final_Write_Up.pdf       # Complete project report
├── Project_Preliminary_Results.pdf       # Interim findings
├── Project_Proposal.pdf                  # Original research proposal
└── README.md                             # This file
```

---

## 💻 Installation

### Prerequisites
- Python 3.12+
- Jupyter Notebook or JupyterLab

### Required Libraries

```bash
pip install pandas numpy scipy scikit-learn matplotlib seaborn
```

### Clone Repository

```bash
git clone https://github.com/yourusername/ml-fairness-insurance.git
cd ml-fairness-insurance
```

### Launch Jupyter

```bash
jupyter notebook
```

---

## 🚀 Usage

### Quick Start

1. **Explore the data:**
   ```bash
   jupyter notebook Insurance_Analyzer.ipynb
   ```

2. **View visualizations:**
   ```bash
   jupyter notebook Data_Visualization.ipynb
   ```

3. **Run bias mitigation:**
   ```bash
   jupyter notebook Gender_Bias_Mitigation.ipynb
   ```

### Running Statistical Analysis

```python
import pandas as pd
from scipy import stats

# Load data
df = pd.read_csv('insurance.csv')

# Basic gender comparison
male_charges = df[df['sex'] == 'male']['charges']
female_charges = df[df['sex'] == 'female']['charges']

# Statistical test
t_stat, p_value = stats.ttest_ind(male_charges, female_charges)
print(f"T-statistic: {t_stat:.4f}, P-value: {p_value:.6f}")
```

### Implementing Fairness Metrics

```python
def calculate_disparate_impact(data):
    """Calculate disparate impact ratio between genders"""
    median_charge = data['charges'].median()
    male_high = (data[data['sex'] == 'male']['charges'] > median_charge).mean()
    female_high = (data[data['sex'] == 'female']['charges'] > median_charge).mean()
    return male_high / female_high if female_high > 0 else 1.0

# Calculate
di_ratio = calculate_disparate_impact(df)
print(f"Disparate Impact Ratio: {di_ratio:.4f}")
print(f"Fair: {'Yes' if 0.8 <= di_ratio <= 1.25 else 'No'}")
```

---

## 🔧 Technologies Used

**Programming & Data Science:**
- **Python 3.12** - Primary programming language
- **pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **scipy** - Statistical testing and analysis

**Machine Learning & Statistics:**
- **scikit-learn** - Linear regression modeling
- **scipy.stats** - Hypothesis testing (t-tests, ANOVA, chi-square)

**Visualization:**
- **matplotlib** - Publication-quality figures
- **seaborn** - Statistical data visualization

**Development Environment:**
- **Jupyter Notebook** - Interactive development and analysis
- **Git** - Version control

---

## 👥 Team

**INFO 4615: Fair Machine Learning** - University of Colorado Boulder, Fall 2025

- **Aiden Dowling** - Statistical Analysis Lead, Technical Implementation
- **Turner Davis** - Data Analysis, Visualization Development
- **Alex Gertzen** - Research Methodology, Literature Review

---

## 📚 Academic References

This research builds upon foundational work in algorithmic fairness:

1. **Cabanillas Silva, P., et al. (2024).** Evaluating gender bias in ML-based clinical risk prediction models. *Journal of Biomedical Informatics*, 157, 104692.

2. **Gervasi, S. S., et al. (2022).** The potential for bias in machine learning and opportunities for health insurers to address it. *Health Affairs*, 41(2), 212-218.

3. **National Women's Law Center (2013).** Women and the Health Care Law in the United States.

4. **Hasanzadeh, F., et al. (2025).** Bias recognition and mitigation strategies in artificial intelligence healthcare applications. *npj Digital Medicine*, 8, Article 154.

5. **Colacci, M., et al. (2025).** A scoping review of algorithmic bias instances and mechanisms in clinical machine learning models. *Journal of Clinical Epidemiology*.

---

## 🔮 Future Work

### Limitations Identified
- Small dataset (1,338 vs. millions in real insurance databases)
- Lacks temporal data to track bias evolution
- Limited to single-factor confound analysis (smoking only)
- Revenue neutrality constraint may limit mitigation effectiveness

### Proposed Extensions
1. **Larger dataset analysis** with temporal tracking
2. **Multi-factor confound examination** (age, BMI, region, smoking combined)
3. **Profit reduction vs. fairness trade-off** studies
4. **Regulatory compliance modeling** for different jurisdictions
5. **Intersectional analysis** (race, ethnicity when data available)
6. **Longitudinal studies** tracking bias changes over time

---

## 🎓 Learning Outcomes

This project demonstrates:
- ✅ Advanced statistical analysis and hypothesis testing
- ✅ Algorithmic fairness metric implementation
- ✅ Bias detection and mitigation strategies
- ✅ Real-world constraint handling (revenue neutrality)
- ✅ Data visualization for technical and non-technical audiences
- ✅ Collaborative research methodology
- ✅ Critical thinking about "fairness by the numbers" vs. real-world equity

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

This is an academic research project completed for INFO 4615 at CU Boulder. While direct contributions are not being accepted, we welcome:

- Questions and discussions via Issues
- Forks for educational purposes
- Citations in related research

---

## 📧 Contact

**Aiden Dowling**  
University of Colorado Boulder  
Email: adowling2123@gmail.com  
Portfolio: [aidendowling.com](https://aidendowling.com)

---

## ⭐ Acknowledgments

- **Professor Beattie** - Course instruction and project guidance
- **CU Boulder Information Science Department** - Research support
- **Anthropic Claude AI** - Technical assistance and workflow automation
- **Fair Machine Learning Research Community** - Foundational frameworks and metrics

---

*This project was completed as part of INFO 4615: Fair Machine Learning at the University of Colorado Boulder in Fall 2025. The research investigates critical questions about algorithmic fairness in insurance pricing and demonstrates that achieving true equity requires looking beyond standard fairness metrics.*
