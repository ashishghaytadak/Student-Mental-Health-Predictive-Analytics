# Mental Health and Wellbeing Analysis: Predicting Anxiety and Depression Among Syracuse Students

### Team

- **Walker Oettl:** Whoettl-g  
- **Karan Salunkhe:** karansalunkhe21  
- **Ashish Ghaytadak:** ashishghaytadak  
- **Rafe Burns:** rafeburns  
- **Ricky Wan:** rickwan102

## Introduction
College student mental health has reached critical levels nationwide, with rising anxiety, depression, and suicidality increasingly straining university counseling centers. Our primary stakeholder, the Syracuse University Barnes Center, faces the challenge of identifying at-risk students early and allocating limited mental health resources efficiently. Current approaches rely heavily on self-referral, leaving many students, particularly those reluctant to disclose distress, undetected.

This project applies machine learning to the 2025 Campus Wellness Survey (4,957 students) to predict anxiety and depression separately, identify their distinct risk factors, and segment students into meaningful intervention profiles. Our Random Forest classifiers achieved 72.55% accuracy for anxiety and 79.04% for depression, and our clustering analysis surfaced groups of students with shared patterns of risk and support needs. These findings can support the Barnes Center in shifting from reactive crisis management to proactive, data-informed outreach.

**Stakeholder Needs:**
1. Early identification of at-risk students before crisis
2. Resource prioritization - who needs intensive care vs group programs
3. Condition-specific programming - do anxiety and depression need different interventions
4. Student segmentation - groups with similar challenges for targeted outreach
5. Evidence-based planning - data to justify resource allocation

## Literature Review

Colleges and universities have long relied on self-report screeners and campus-wide wellness surveys to assess student mental health. Historically, these have produced evidence that depression, anxiety, and suicidality are prevalent and unequally distributed across student subgroups. These survey approaches scale well but depend on self-disclosure and often fail to surface patterns among students who do not seek help, limiting the timeliness and targeting of interventions. [^1]

Recent work shows that unsupervised learning on multi-item campus screening data can uncover profiles of student well-being, and that these profiles can support group-tailored feedback and outreach rather than one-size-fits-all programming. At the same time, current practice has limits: results may not generalize across campuses, depend heavily on survey wording, and produce clusters that are hard to interpret. [^2] This requires validating models carefully and ensuring the scope of our study stays limited to the campus the data are derived from.

## Data and Methods
### Data
In the Spring of 2025, the Barnes Center at Syracuse University administered a health and wellness survey through Qualtrics. The purpose of this survey was to gauge student mental health levels on campus. Many of the questions revolved around behavioral patterns and mental health stigmas; additionally, three commonly used clinical screeneing were included in the survey, which included the PHQ-2, GAD-2, and Kessler-6. 

**Dataset:**
- Students: 4,957 responses  
- Variables: 271 → 219 after cleaning → 67 for modeling  
- Domains: Mental health, sleep, physical health, social wellbeing, substance use, academic stress

**Prevalence:**
- Anxiety (GAD-2 ≥ 3): 36.0% (1,526 students)  
- Depression (PHQ-2 ≥ 3): 20.8% (884 students)
#### Target Variables
Students were classified as high-anxiety or high-depression through 2 commonly used clinical screening questionaries. Generalized Anxiety Disorder 2-item scale (GAD-2) measures anxiety while the Patient Health Questionnaire 2-item scale (PHQ-2) accounts for depression. The 2 questions asked in each screening can be found below, along with the scale students use to respond. Scores from the same test are added together so that totals greater than 3 indicate probable clinical significance. In this dataset, 36% and 20% of students screened positive for anxiety and depression, respectively. 

| Screening Test | Question | Scale |
|------|----------------|-------|
| PHQ-2 | Little interest or pleasure in doing things | 0=Not at all, 1=several days, 2=more than half the days, 3=nearly every day
| PHQ-2 | Feeling down, depressed or hopeless | 0=Not at all, 1=several days, 2=more than half the days, 3=nearly every day
| GAD-2 | Feeling nervous, anxious or on edge | 0=Not at all, 1=several days, 2=more than half the days, 3=nearly every day
| GAD-2 | Not being able to stop or control worrying | 0=Not at all, 1=several days, 2=more than half the days, 3=nearly every day

Additionally, the plots below show the distibution of PHQ-Total and GAD-Total, where scores greater than or equal to 3 indicate a possible likelihood of depression or anxiety.

![Feature Importance - Anxiety](GADtotal.png)
![Feature Importance - Anxiety](phqTotal.png)


### Methods
#### Feature Engineering & Consolidation
In order to reduce dimensionality and improve the overall interpretability of the model, the original 271 features derived from the survey’s questions were condensed into 67 features that were engineered based on similarities. Doing these transformations reduced redundancy in questions that were asked on the survey. Key transformations included:
-   **Sleep Quality** - Four indicators of sleep were averaged to build an overall sleep metric
-   **Substance Uses** - Grouped together uses of hard drugs, including cocaine, heroin, or ketamine
-   **Financial Stressors** - Categorized into basic needs (food, housing, healthcare) and academic stress (tuition, textbooks, social expenses)

To prevent data leakage issues, all variables that directly related to the target outcomes, risk of depression or anxiety, were excluded; this included responses to PHQ, GAD, and Kessler Phycological Distress questions. However, factors such as loneliness and resilience were kept as they represent predictive social conditions, rather than symptom measures. 

#### Classification Approach

Random Forest classifiers were employed for predicting high anxiety (GAD_high) and high depression (PHQ_high) because of their ability to handle feature interactions and mixed data types. Separate models were trained for each outcome. Because of the imbalanced nature of mental health outcomes, SMOTE was used in the training pipeline to generate synthetic minority class examples; this was done to prevent majority class balance while preserving information from both classes. Hyperparameters were optimized with a random search with the goal of maximizing recall, which prioritizes identifying at-risk students over overall accuracy. This reflects the reality that it false negatives (missed at-risk students) carry greater consequences than false positives (unnecessary identifications) in mental health contexts. Data was split 80/20 or training and testing; all preprocessing and SMOTE operations were applied only to training data to prevent data leakage.

#### Clustering Approach

Clustering analysis was used to build profiles of students who exhibited 
Clustering used the only the top ranked features from Random Forest’s feature importance scores, as these represents the strongest predictors of mental health outcomes. Four feature counts (10, 15, 20, and 15) were used to test the optimal dimensionality for cluster formation. DBSCAN and HDBSCAN were the two types of clustering mechanisms chosen for this analysis. These were chosen over other algorithms such as K-Means due to their ability to:
-   Identify clusters of arbitrary/elliptical shape
-   Detect outliers as noise rather than forcing all points into clusters
-   Determine cluster count automatically or through density thresholds 

All features were standardized using StandardScaler prior to clustering. A Grid Search was then utilized to evaluate different parameter combinations such as minimum cluster size and minimum samples for HDBSCAN, and epsilon and minimum samples for DBSCAN. The best performing configuration for each algorithm and target was selected based on maximum silhouette score. 

### Supporting Files
completeAnalysis.ipynb - Complete Analysis including preprocessing, classification, and clustering

eda (updated).ipynb - Exploratory Data Analysis

## Results
### Classification Results
#### Anxiety Prediction Model
The anxiety model correctly identified just over half of high-anxiety students. While this number does seem quite low, it is somewhat encouraging to see that the model is able to perform this well despite not being trained on any features that could serve as indications of a student's mental health. Additionally, when looking at the precision the model scored, 64.49% of students flagged as high risk actually exhibited anxiety; this indicates a relatively low false positive rate. Overall, the model achieved 72.55% accuracy. 

Academic perfectionism (saps_low_avg) is the strongest predictor of anxiety; therefore, students with unrealistically high standards who feel they are falling short are at the highest risk. Furthermore, social factors, like loneliness and sense of belonging (SOB) collectively account for roughly 17% of predictive power, which means that social isolation is a critical anxiety driver. Sleep problems (sleep_avg) are also predictive of anxiety. The performance metrics of the model can be found below, along with a feature importance plot showing what the most important predictors of anxiety were.

**Performance Metrics:**
- **Recall: 53.56%** 
- **Precision: 64.49%**
- **Accuracy: 72.55%**
- **F1-Score: 0.5852**

![Feature Importance - Anxiety](top_20_features__anxiety_model.png)

#### Depression Prediction Model
Depression showed to be more difficult to predict than anxiety. The Random Forest model trained to identify students at risk of depression was only able to identify around 40% of all cases. The precision of 50% means that only half of students identified as potentially having depression were true cases. Despite this low recall and precision, overall accuracy was 79.04%, which was better than the anxiety model.

Many of the same features were among the most important in predicting depression as anxiety. Loneliness and sense of belonging were again among the most important features. Resilience (resi_total) was among the top features surprisingly, which may mean that students who reported being more resilient against setbacks may have somewhat of a buffer against depression. Model performance metrics and a feature importance plot can be found below. 

**Performance Metrics:**
- **Recall: 41.52%** (primary metric)
- **Precision: 50.00%**
- **Accuracy: 79.04%**
- **F1-Score: 0.4537**

![Feature Importance - Anxiety](top_20_features__depression_model.png)

### Clustering Results
Different clustering mechanisms had different successes and revealed different insights, which are discussed below. The best HDBSCAN and DBSCAN models found through the gird search, evaluated on silhouette score, were analyzed. The table below shows the results of the grid search, which includes how many of the strongest features from the Random Forest models were used and other parameters; additionally, the number of clusters each algorithm found, the coverage, and silhouette score are also displayed. Additionally, the plot below shows a t-sne representation of the clustering results.

| Model | Algorithm | Features | min_cluster_size | min_samples | eps | Clusters | Coverage | Silhouette |
|-------|-----------|----------|------------------|-------------|-----|----------|----------|------------|
| Anxiety | HDBSCAN | 25 | 30 | 15 | - | 2 | 14.2% | 0.1983 |
| Anxiety | DBSCAN | 10 | - | 20 | 1.0 | 3 | 11.1% | 0.3064 |
| Depression | HDBSCAN | 10 | 30 | 15 | - | 4 | 76.0% | 0.1962 |
| Depression | DBSCAN | 10 | - | 5 | 2.5 | 2 | 97.9% | 0.4790 |

![Feature Importance - Anxiety](best_clustering_tsne_visualization.png)

#### Anxiety Clustering
The best DBSCAN clustering model with anxiety identified 3 clusters with 11.1% coverage. All of the clusters were relatively small, representing about 200 students each, while the rest of the data points were classified as noise. Cluster 0 had an anxiety rate of 13.6%; none of the students in this profile exhibited loneliness, and they had virtually no use of any therapy services despite reporting academic stresses. Cluster 1 similarly had a low anxiety rate (10.6%); these students had very low academic perfection expectations. Additionally, these students had high GPA's (average of 3.76) and nearly 40% were a part of Greek life on campus. Cluster 2 consisted of a small population where 25.8% of students exhibited anxiety, yet 100% of these cases demonstrated loneliness. The noise group of students, which represented the vast majority of survey participants, had an anxiety rate of 38.9%; due to the overwhelming number of students in this cluster (88.9% or survey respondents), this may indicate that anxiety manifests through highly individualized combinations of risk factors.

HDBSCAN revealed 2 clusters which represented only 14.2% of respondents, while the rest were classified as noise. These 2 clusters showed 2 very gender-specific anxiety profiles. Cluster 0 consisted of purely male students, and only 5.1% of them exhibited anxiety. These students had very low perfectionism standards, strong academic performance (average GPA 3.66), and nearly no therapy utilization. Cluster 1, on the other hand, was composed of only female students where 18.7% were flagged for anxiety. These individuals had high participation in Greek life (33%), high resilience levels, and high academic performance (average 3.79 GPA). Lastly, the noise population, which similarly to the DBSCAN noise group represented a large portion of respondents, had an elevated anxiety rate of 39.7%. This shows that the majority of anxiety cases result from unique combinations of risk factors that are difficult to categorize of cluster. 

#### Depression Clustering
The DBSCAN clustering employed with the strongest predictors of depression achieved 97.9% coverage and found 2 clusters. Cluster 0 was massive and represented over 4,000 students; 19% of these students experienced depression, and 27% of them were already taking advantage of mental health resources. Cluster 1 was a very small group of students who all were experiencing depression. These individuals experienced a very low sense of belonging, lower academic performances, were all males, and 80% were not in therapy (0% in therapy, 20% on medication only, 20% with no treatment at all), indicating they are falling through the cracks of campus mental health services despite being at extreme risk. The noise population, which consisted of about 90 individuals, had a depression rate of 62.8%. 

The depression HDBSCAN clustering model was able to profile 76% of students into 4 groups. Cluster 0, which accounted for roughly 350 people, had a depression rate of 31.8%. All of these individuals were using at least one form of therapy and 34% were using medication already. Only 8% of respondents in cluster 1 exhibited cases of depression; similar to cluster 0, these individuals had 100% therapy engagement, strong senses of belonging and trust in friendship. This provides evidence that therapy works when social support is present. Cluster 2 consisted of around 1,000 students, 22.7% of which experience depression. These students are often times potentially very lonely and are not frequently seeking therapy or mental health support. Cluster 3 had a depression rate of only 5.4% and consisted of over 1,300 students. Virtually none of these people experience loneliness and have excellent senses of belonging and friendships. The noise group, approximately 1,000 students, had a depression rate of 40.8%. Individuals in this group show to be the most at-risk for depression and would likely benefit from some sort of mental health intervention or support system. 

## Discussion
This analysis of nearly 5,000 Syracuse University students yielded several critical insights for campus mental health services. First, we were able to determine that loneliness is one of the biggest factors in an individual's mental health. Across all models, loneliness emerged as one of the most important predictors of anxiety and depression. Students experiencing loneliness showed 2-5 times higher rates of mental health issues compared to socially connected peers. Clustering showed that there are groups of lonely individuals that may be experiencing depression or anxiety yet are not participating in any forms of therapy. Building off this, the clustering shows that therapy and mental health support systems work, but their effects are magnified in the presence of social support. For example, the depression HDBSCAN cluster 3 consisted of individuals who have a connection to their classmates and the depression rate of this group was only 5%. 

Therefore, our recommendations to Syracuse University's Barnes Center would be to focus efforts on identifying lonely students, as they are the ones most at risk. Intervention strategies could include organizing group sessions or activities, to bring together individuals experiencing the same struggles. Many people have a difficult time finding a home or community on campus and putting together programs to reduce this is imperative to improving the mental health of the student body. Furthermore, allocating resources to identifying at-risk students, such as asking RAs to meet individually with students to assess the involvement on campus, may help in finding which students should be the focus of targeted outreach. 

## Limitations
Identifying depression and anxiety without including any kind of indication on one's mental health status makes prediction and clustering very difficult; therefore, the results we obtained may not reflect the full potential of available survey data. To prevent data leakage, we excluded direct symptom measures that would have otherwise inflated model performance. While this ensures our models predict mental health from upstream risk factors rather than symptoms themselves, which makes them suitable for proactive screening of students who haven't yet disclosed problems, it also limits recall and identification to 41-54%. Furthermore, Anxiety clustering achieved only 11-14% coverage, with 86-89% of students classified as noise, making it difficult to develop group-based interventions for the majority of anxious students. Addititionally, this data is subject to bias as it solely relies on self reported data. Moreover, because our dataset us based on students who only attend Syracuse University, the models built may only capture patterns specific to this campus rather than those that exist across all students; this limits generalizability of our models as they may be overfit with our own sample. Additionally, because our analysis revolves around a lot of mental health data, there is a risk that the results could be misused for individual assessment. For example, stakeholders could use the findings as a diagnostic tool rather than exploratory research; students could be inadvertently flagged as "at risk" without a proper medical evaluation.

## Future Work
Future research could involve the participation of students over their entire academic career at Syracuse University. This would allow for the tracking of how an individual's mental health progresses through their 4 years in college. For example, a freshman who has a hard time adjusting to college may eventually grow to have a very positive mental health by the time they graduate. However, this would require participation at least once a semester. Another future expansion, combining the survey data used in this analysis with other university databases may help to create a more wholistic perspective on a student's mental health. This could include looking at class history/workload or looking at where student ID swipes occur. This however may present serious privacy concerns. Finally, more complex machine learning methods could be employed, such as ensemble methods or deep learning architectures, as these could 

## Citations
[^1]: Eisenberg D, Gollust SE, Golberstein E, Hefner JL. Prevalence and correlates of depression, anxiety, and suicidality among university students. Am J Orthopsychiatry. 2007 Oct;77(4):534-42. doi: 10.1037/0002-9432.77.4.534. PMID: 18194033. (Abstract-Only)

[^2]: Lee, S., Lim, J., Lee, S. et al. Group-tailored feedback on online mental health screening for university students: using cluster analysis. BMC Prim. Care 23, 19 (2022). https://doi.org/10.1186/s12875-021-01622-6
