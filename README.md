# Cumulative Anticholinergic Burden and Dementia in UK Older Adults

A matched case-control study using CPRD Gold primary care data with a 12-month exposure window

**Project overview**

This dissertation investigated the association between cumulative anticholinergic medication burden and dementia among adults aged 65 and over in the UK.

Anticholinergic medications are commonly prescribed to older adults for conditions including bladder disorders, respiratory conditions and depression. As these medications inhibit the action of acetylcholine, a neurotransmitter involved in memory and other cognitive functions, cumulative exposure has been investigated as a potential risk factor for cognitive decline and dementia.

Using routinely collected electronic health records from the Clinical Practice Research Datalink (CPRD) Gold database, this study examined whether cumulative anticholinergic burden was associated with dementia diagnosis after accounting for demographic characteristics and selected comorbidities. A secondary analysis explored differences in anticholinergic burden and comorbidity profiles across dementia subtypes.

**Research aims**

The primary aim was to quantify the association between cumulative anticholinergic burden and dementia diagnosis in older adults.

The secondary objectives were to:

Compare demographic characteristics and comorbidity profiles between dementia cases and matched controls.

Examine cumulative anticholinergic burden during the 12 months preceding the index date.

Investigate the association between cumulative anticholinergic burden and dementia using progressively adjusted logistic regression models.

Explore anticholinergic prescribing patterns and comorbidity distributions across dementia subtypes.

**Data and study design**

A matched case-control study was conducted using CPRD Gold, a longitudinal UK primary care database containing routinely collected electronic health records.

The final study population comprised 492,794 individuals aged 65 and over:

114,564 individuals with a recorded dementia diagnosis (cases).

378,230 individuals without a recorded dementia diagnosis (controls).

Cases and controls were matched by year of birth and gender, at an approximate ratio of 1:3.3.

Dementia cases were identified using curated clinical code lists, with additional ascertainment from referral and therapy records where appropriate.

**Exposure and variables**

The primary exposure was cumulative anticholinergic burden, measured using the Anticholinergic Cognitive Burden (ACB) scale.

Medication product codes were identified using the CPRD Code Browser and cross-referenced against an anticholinergic medication lookup table. Individual medication scores were assigned according to their anticholinergic effect:

Score 1: Low anticholinergic effect.

Score 2: Moderate anticholinergic effect.

Score 3: High anticholinergic effect.

Cumulative burden was calculated by summing the scores of distinct anticholinergic medications recorded during the 12 months before the index date.

The analysis also considered age, gender and five baseline comorbidities:

Chronic obstructive pulmonary disease (COPD).

Chronic kidney disease.

Diabetes.

Hypertension.

Heart failure.

A secondary analysis explored four dementia categories: Alzheimer's disease, arteriosclerotic vascular dementia, disease-related dementia and other dementias.

**Data processing and statistical analysis**

Data extraction, cleaning, subset selection, variable construction and descriptive analysis were conducted using Python in Jupyter Notebook. Statistical modelling was performed in R using RStudio, with visualisations produced in both environments.

The analytical workflow included:

Identifying eligible cases and matched controls using clinical coding and demographic criteria.

Developing and applying clinical code lists for dementia and comorbidities.

Mapping anticholinergic medication codes to burden scores.

Calculating cumulative anticholinergic burden over the 12-month exposure period.

Comparing baseline demographic and clinical characteristics between cases and controls.

Conducting binary logistic regression using unadjusted, partially adjusted and fully adjusted models.

Assessing potential multicollinearity using variance inflation factors (VIF).

Exploring dementia subtype distributions and comorbidity patterns through descriptive analysis and visualisation.

The regression models estimated odds ratios (ORs), 95% confidence intervals and p-values.

**Key findings**

The study identified a statistically significant association between cumulative anticholinergic burden and dementia diagnosis.

The mean cumulative ACB score was higher among cases than controls:

Dementia cases: 2.08.

Controls: 1.11.

The association remained consistent across all three logistic regression models, with a fully adjusted odds ratio of 1.20 (95% CI: 1.196–1.203; p < 0.001) per unit increase in cumulative ACB score.

Among the comorbidities included in the fully adjusted model, diabetes showed the strongest association with dementia (OR 1.11), followed by COPD (OR 1.09).

The exploratory dementia subtype analysis found differences in mean cumulative anticholinergic burden and prescribing prevalence across the four categories. Disease-related dementia had the highest mean cumulative ACB score, while Alzheimer's disease had the lowest.

**Limitations**

Several limitations should be considered when interpreting the findings:

Anticholinergic exposure was measured over a 12-month period and may not capture longer-term cumulative exposure.

Medication dosage, treatment duration and adherence were not incorporated into the cumulative burden measure.

Prescription records may not reflect actual medication use.

The identification of dementia using multiple sources, including some ambiguous diagnosis-related records, may have affected the precision of diagnosis dates.

Residual confounding may remain despite adjustment for selected demographic and clinical variables.

The matched case-control analysis used binary rather than conditional logistic regression.

Consequently, the findings demonstrate an association rather than establishing a causal relationship between anticholinergic burden and dementia.

**Conclusion**

This study found that higher cumulative anticholinergic medication burden was associated with increased odds of dementia diagnosis among UK adults aged 65 and over. The association remained statistically significant after adjustment for age, gender and selected comorbidities.

The findings highlight the importance of considering cumulative medication burden when reviewing prescriptions for older adults, particularly those with multimorbidity and polypharmacy. Further research incorporating longer exposure periods, medication dosage and duration, and more precise dementia ascertainment would help strengthen the evidence.

**Technologies and methods**

Programming: Python, R

Environment: Jupyter Notebook, RStudio

Data analysis: Data cleaning, cohort construction, clinical code-list development, medication mapping, feature construction and descriptive statistics

Statistical methods: Binary logistic regression, odds ratios, confidence intervals, confounder adjustment and variance inflation factor analysis

Visualisation: Histograms, boxplots, comparative plots and heatmaps
