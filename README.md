# Age_Based_Classification_and_Outcomes_in_Pediatric_Heart_Failure
A machine learning project analyzing pediatric heart failure outcomes with age-based classification. Features Random Forest, XGBoost, and SHAP explainable AI for clinical decision support in pediatric cardiology.


## 🔬 Key Findings

### Model Performance
- **Random Forest**: Accuracy 85.2%, F1-Score 86.4%
- **XGBoost**: Accuracy 83.6%, F1-Score 84.7%
- **Best Model**: Random Forest

### Top 5 Important Features (SHAP Analysis)
1. `thal_3.0` - Thalassemia type
2. `ca_0.0` - Number of major vessels
3. `cp_4.0` - Chest pain type
4. `thal_7.0` - Thalassemia type
5. `oldpeak` - ST depression induced by exercise

## 🚀 Installation & Usage

### Prerequisites
```bash
pip install -r requirements.txt

# Age-Based Classification and Outcomes in Pediatric Heart Failure

## 📋 Project Overview
This research project implements machine learning models to analyze and predict outcomes in pediatric heart failure patients using age-based classification. The study focuses on developing clinically actionable insights through explainable AI techniques.

## 🎯 Key Objectives
- Develop age-stratified predictive models for pediatric heart failure outcomes
- Identify key clinical biomarkers across different pediatric age groups
- Provide interpretable AI explanations for clinical decision support
- Create a reproducible analysis pipeline for pediatric cardiology research

## 🔬 Methodology
- **Data**: Pediatric heart failure patient data with age stratification
- **Models**: Random Forest + XGBoost for classification
- **Explainability**: SHAP values for model interpretability
- **Evaluation**: Precision-recall metrics, cross-validation, clinical relevance assessment

## 👶 Age Groups Classified
- Neonates (0-28 days)
- Infants (29 days-1 year)
- Young children (1-5 years)
- Older children (6-12 years)
- Adolescents (13-18 years)

## 🚀 Clinical Applications
- Early identification of high-risk pediatric patients
- Age-specific treatment planning
- Resource allocation in pediatric cardiology units
- Clinical decision support tools for pediatric cardiologists