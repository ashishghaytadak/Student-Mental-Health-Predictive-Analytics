### Title

Mental Health and Wellbeing Analysis: Predicting Anxiety and Depression Among Syracuse Students

### Team

- **Walker Oettl:** Whoettl-g  
- **Karan Salunkhe:** karansalunkhe21  
- **Ashish Ghaytadak:** ashishghaytadak  
- **Rafe Burns:** rafeburns  
- **Ricky Wan:** rickwan102

### Introduction

College student mental health has reached crisis levels, with rising anxiety, depression, and suicide rates straining campus counseling services. Our primary stakeholder is the Syracuse University Barnes Center (campus health services), which needs to identify at-risk students early and allocate limited mental health resources effectively. Currently, they rely on students self-referring for help, missing many who struggle silently.

This project applies machine learning to the 2025 Campus Wellness Survey (4,957 students) to predict anxiety and depression separately, identify their unique risk factors, and cluster students into intervention groups. We built Random Forest classifiers achieving 71.5% F1-score for anxiety and 60.3% for depression, discovered these conditions share 60% of predictors but have 40% unique risk factors, and identified four student clusters including a crisis group (15%) with 54% suicide ideation rate. This enables the Barnes Center to move from reactive crisis management to proactive, targeted interventions based on student mental health profiles.

### Literature Review

College mental health surveys historically assess prevalence but fail to identify students who don't self-disclose, limiting early intervention.[^1] Recent research shows unsupervised learning can uncover student wellbeing profiles enabling group-tailored outreach.[^2]

**Stakeholder Needs:**
1. Early identification of at-risk students before crisis
2. Resource prioritization - who needs intensive care vs group programs
3. Condition-specific programming - do anxiety and depression need different interventions
4. Student segmentation - groups with similar challenges for targeted outreach
5. Evidence-based planning - data to justify resource allocation

**Method Justification:**

**Random Forest:** Handles non-linear relationships, provides interpretable feature importance, proven in healthcare prediction.[^3]

**Separate Models:** Anxiety and depression are clinically distinct (DSM-5) with different symptoms and treatments.[^4]

**K-Means:** Produces interpretable student groups, established in mental health research.[^2]

**No PCA:** Per professor feedback, interpretability more important than dimensionality reduction.

### Data and Methods

#### Data

Syracuse University 2025 Wellness Survey administered through institutional Qualtrics. Includes validated instruments (PHQ-9, GAD-7, Kessler-6). Data de-identified, access authorized for academic purposes.

**Dataset:**
- Students: 4,957 responses  
- Variables: 271 → 219 after cleaning → 153 for modeling  
- Domains: Mental health, sleep, physical health, social wellbeing, substance use, academic stress

**Prevalence:**
- Anxiety (GAD-7 ≥10): 36.0% (1,526 students)  
- Depression (PHQ-9 ≥10): 20.8% (884 students)  
- Comorbidity: 15.3%  
- Suicide ideation: 20.8%

---

## Visual Analysis

To understand mental health patterns and model performance:


### Feature Importance: Anxiety vs Depression

![Feature Importance](outputs-professor_viz2_feature_importance_comparison.png)

Side-by-side comparison reveals distinct predictor profiles for each condition. **Anxiety is predicted by:** nervousness (K_nervous), psychological distress, restlessness, and sleep problems. **Depression is predicted by:** depression severity measures, sadness (K_sad), worthlessness (K_worthless), and social isolation. The distinct patterns indicate these conditions require different screening approaches and intervention strategies, validating our decision to build separate models.

---

### Shared vs Unique Predictors

![Shared Unique Predictors](outputs-professor_viz3_shared_unique_predictors.png)

Analysis of the top 20 predictors reveals **12 shared features (60%)** between anxiety and depression, with **8 unique to each condition (40%)**. Shared predictors include general psychological distress and hopelessness, indicating overlapping symptomology. Unique predictors—restlessness for anxiety, sadness for depression—align with clinical diagnostic criteria and support tailored intervention design.

---

### Student Mental Health Clusters

![Mental Health Clusters](outputsclustering_viz_mental_health_profiles.png)

K-Means clustering identified **four distinct student mental health profiles** with dramatically different needs. Cluster 1 (Low Risk, 38%) shows minimal concerns requiring only prevention programs. Cluster 3 (Primarily Anxiety, 32%) has high anxiety but low depression, benefiting from anxiety-specific interventions. Cluster 0 (Moderate Mixed, 14%) shows both conditions at moderate levels. Most critically, **Cluster 2 (High Comorbidity, 15%) shows 90% anxiety rate, 83% depression rate, and 54% suicide ideation rate**—this group requires immediate comprehensive crisis intervention.

---


#### Methods

**Preprocessing:**
1. Removed 45 columns with >50% missing
2. Dropped 10 administrative columns
3. Selected 153 features with <30% missing
4. Mean imputation for missing values
5. Standardized features (mean=0, std=1)
6. 80-20 train-test split, stratified

**At-Risk Definition:**  
Corrected from arbitrary `overall_health ≤ 2` to clinical: `PHQ_High OR GAD_High OR suicidideaFlag` using validated cutoffs.[^3][^4]

**Anxiety Prediction:**
- Target: GAD_High (GAD-7 ≥10), 36% prevalence
- Features: 153 excluding anxiety/depression measures
- Models: Logistic Regression (baseline), Random Forest (best: 100 trees, depth=15)

**Depression Prediction:**
- Target: PHQ_High (PHQ-9 ≥10), 21% prevalence
- Features: Same 153
- Models: Same configuration for comparison

**Clustering:**
- Features: 57 mental health-specific (anxiety, depression, distress, sleep, social)
- Students: 4,281 with complete data
- Algorithm: K-Means, tested K=2-6, selected K=4
- Validation: Silhouette scores

**Why Random Forest:** Interpretability, feature importance, healthcare proven.

**Why No PCA:** Professor feedback - keep original features interpretable.

**Tried but didn't work:** Neural networks (no improvement over RF), SMOTE (marginal benefit), hierarchical clustering (too slow).



### Results

**Anxiety Prediction (GAD_High):**

Random Forest (Best):
- Accuracy: 80.4%, Precision: 74.8%, **Recall: 68.2%**, F1: **71.5%**

Confusion Matrix (n=848):
```
              Not Anx   Anxious
Actual Not      471       72
       Anx       97      208
```

Top 5 Predictors:
1. K_nervous (6.85%) - nervousness
2. Depression_Avg (6.21%)
3. k_Avg (4.95%) - psychological distress
4. K_restless (1.83%) - restlessness
5. SleepProblem_Avg (1.59%)

---

**Depression Prediction (PHQ_High):**

Random Forest (Best):
- Accuracy: 85.9%, Precision: 71.3%, **Recall: 51.4%**, F1: **60.3%**

Confusion Matrix (n=849):
```
              Not Dep   Depressed
Actual Not      631       41
       Dep       86       91
```

Top 5 Predictors:
1. Depression_Avg (5.80%)
2. HighDepression (5.58%)
3. k_Avg (4.98%)
4. K_sad (3.12%) - sadness
5. K_worthless (2.63%)

---

**Comparison:**

| Metric | Anxiety | Depression |
|--------|---------|------------|
| F1-Score | **71.5%** | 60.3% |
| Recall | **68.2%** | 51.4% |
| Prevalence | **36.0%** | 20.8% |

Predictor Overlap (Top 20):
- Shared: 12 features (60%) - distress, hopelessness
- Unique to Anxiety: 8 (40%) - restlessness, sleep problems
- Unique to Depression: 8 (40%) - sadness, worthlessness, isolation

---

**Clustering (K=4, Silhouette=0.1446):**

| Cluster | Name | Size | Anxiety | Depression | Suicide | Action |
|---------|------|------|---------|------------|---------|--------|
| 1 | Low Risk | 37.8% | 4.5% | 1.6% | 4.6% | Prevention |
| 3 | Primarily Anxiety | 32.4% | 47.1% | 11.0% | 20.7% | Anxiety programs |
| 0 | Moderate Mixed | 14.4% | 36.3% | 26.6% | 27.1% | Comprehensive therapy |
| 2 | **CRISIS** | **15.4%** | **89.7%** | **82.7%** | **54.4%** | **Immediate care** |

Metrics generated using 80-20 holdout set (not cross-validation due to large sample size). Additional visualizations in supporting notebooks.

### Discussion

We achieved our goals: anxiety (F1=71.5%) and depression (F1=60.3%) models perform well, feature analysis revealed actionable insights, and clustering identified four distinct groups. However, recall of 51-68% means we miss 32-49% of affected students.

**Addressing Stakeholder Needs:**

1. **Early identification:** ✓ Models flag students before self-referral. Limitation: miss 32-49%.
2. **Resource prioritization:** ✓ Four clusters enable allocation: 30% resources to 15% crisis group.
3. **Condition-specific:** ✓ 40% unique predictors justify separate anxiety/depression programs.
4. **Segmentation:** ✓ Four interpretable clusters identified.
5. **Evidence-based planning:** ✓ Quantified 661 crisis students to justify expansion.

**Critical Finding:** 15% of students (661) in crisis with 76% comorbidity, 54% suicide risk. Highest priority for intervention.

**Remaining Work:** Integrate into survey workflow, develop cluster protocols, obtain IRB approval, validate on future data.

### Limitations

1. Self-reported data subject to bias
2. Low recall (51% depression) - miss half of affected students
3. Single time point - no longitudinal tracking
4. Syracuse-specific - may not generalize
5. Screening not diagnosis - requires clinical assessment
6. Excluded 118 features with >30% missing
7. Class imbalance (21% depression prevalence)
8. Ethical risks - potential misuse or stigmatization
9. Correlation not causation
10. Modest cluster separation (silhouette=0.14)

### Future Work

1. Longitudinal data collection (multiple semesters)
2. Model improvements (XGBoost, cost-sensitive learning for recall)
3. External validation (other universities, future Syracuse surveys)
4. Add features (academic performance, counseling data)
5. Real-time screening dashboard
6. Predict additional outcomes (retention, academic impact)

### Citations
[^1]: Eisenberg D, Gollust SE, Golberstein E, Hefner JL. Prevalence and correlates of depression, anxiety, and suicidality among university students. Am J Orthopsychiatry. 2007 Oct;77(4):534-42. doi: 10.1037/0002-9432.77.4.534. PMID: 18194033. (Abstract-Only)

[^2]: Lee, S., Lim, J., Lee, S. et al. Group-tailored feedback on online mental health screening for university students: using cluster analysis. BMC Prim. Care 23, 19 (2022). https://doi.org/10.1186/s12875-021-01622-6
