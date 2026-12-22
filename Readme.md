💊 MedInsight — Medication Utilisation & Cost Analytics

Exploring Patient Medication Utilisation, Expenditure Variation and Cost Trends Using Power BI

"Executive Overview" (images/executive_overview.png)

Tools: Power BI • DAX • Power Query • Data Modelling • Healthcare Analytics

---

📖 Project Overview

Medication utilisation and expenditure are important considerations in healthcare resource planning, medicines optimisation and population health management.

In this project, I used synthetic Synthea healthcare data to analyse recorded medication activity, patient utilisation patterns and medication expenditure.

The project was guided by a practical stakeholder question:

How does medication utilisation and expenditure vary across patient groups over time, and which patterns warrant further investigation?

I developed an interactive Power BI report to help stakeholders explore medication activity, compare patient groups and monitor expenditure trends.

A key consideration throughout the analysis was recognising that higher medication utilisation does not automatically indicate inappropriate prescribing or inefficient healthcare spending.

Differences may reflect chronic disease burden, treatment complexity, multiple conditions, long-term therapies and age-related healthcare needs.

The analysis therefore focuses on identifying patterns for further investigation rather than making unsupported clinical conclusions.

---

🎯 Stakeholders

The dashboard is designed primarily for:

- Medicines Optimisation Teams
- Pharmacy and Medication Management Teams
- Healthcare Finance Teams
- Resource Planning Teams

It may also support Healthcare Data Analysts, Population Health Analysts, Clinical Governance Teams and Service Managers.

---

❓ Business Questions

The analysis was guided by five business questions:

1. What is the overall scale of recorded medication activity and expenditure?
2. How does medication utilisation vary across patient groups?
3. Which patient segments account for the greatest medication expenditure?
4. How does medication expenditure change over time?
5. Which utilisation or expenditure patterns warrant further investigation?

These questions informed the data preparation, modelling, DAX development and dashboard design.

---

🗂️ Dataset Overview

The project uses synthetic healthcare data generated with Synthea.

Table| Records| Purpose
DimPatient| 1,163| Patient demographics and segmentation
FactMedication| 56,430| Medication episodes and expenditure
DimMedication| 170| Medication descriptions
FactConditions| Various| Patient condition history
DimDate| Calendar table| Time-based analysis

Understanding the Data Grain

- FactMedication: One row represents one recorded medication episode. A patient can therefore appear multiple times.
- DimPatient: One row represents one unique patient.

Understanding this distinction was important when calculating patient-level measures. I used "DISTINCTCOUNT()" to avoid counting medication episodes as individual patients.

---

✅ Data Quality Assessment

Before analysis, I performed validation checks covering:

- Missing patient identifiers
- Missing medication descriptions
- Invalid dates
- Duplicate patient records
- Duplicate medication episodes
- Relationship key consistency
- Data type validation
- Missing medication stop dates

Handling Missing Stop Dates

Records with missing medication stop dates were retained because a missing stop date does not necessarily indicate invalid data. It may represent ongoing medication or an episode without a recorded end date.

---

🛠️ Data Preparation

Using Power Query, I:

- Imported the source datasets.
- Assigned appropriate data types.
- Validated identifiers.
- Prepared medication start and stop dates.
- Created medication duration fields.
- Created medication status fields.
- Calculated patient age.
- Created patient age groups.
- Prepared fact and dimension tables.
- Validated data model relationships.

---

⭐ Star Schema Data Model

I organised the solution using a star-schema approach to support consistent filtering and efficient analysis.

"Star Schema Data Model" (images/star_schema.png)

          DimDate
             |
             v
DimPatient ---> FactMedication <--- DimMedication
                     |
                     v
                FactConditions

Why I Used a Star Schema

Separating medication activity, patient information, medication information and calendar attributes provided:

- Improved model organisation
- Reduced unnecessary duplication
- Simpler DAX calculations
- Consistent filtering behaviour
- Easier report maintenance

---

📏 DAX Measures

I developed DAX measures to answer the business questions and support the report's interactive analysis.

Total Patients

Total Patients =
DISTINCTCOUNT(DimPatient[Id])

Total Medication Episodes

Total Medication Episodes =
COUNTROWS(FactMedication)

Total Medication Cost

Total Medication Cost =
SUM(FactMedication[TOTALCOST])

Average Cost Per Patient

Average Cost per Patient =
DIVIDE(
    [Total Medication Cost],
    [Total Patients],
    0
)

Additional measures included:

- Medication Utilisation Rate
- Patients with Medication
- Month-on-Month Cost Change
- Year-on-Year Cost Change
- Rolling 3-Month Medication Cost
- Previous Month Cost
- Previous Year Cost

These measures supported patient segmentation, utilisation comparisons and expenditure trend analysis.

---

📊 Dashboard 1 — Executive Overview

"MedInsight Executive Overview" (images/Med_overview.png)

The Executive Overview provides stakeholders with a high-level summary of medication activity and expenditure.

Key Metrics

Metric| Value
Total Patients| 1,163
Patients with Medication Activity| 1,117
Medication Episodes| 56,430
Total Medication Expenditure| $73.91M

Key Findings

- Approximately 96% of patients had recorded medication activity.
- Total recorded medication expenditure exceeded $73.91 million.
- 93.5% of medication episodes were classified as stopped.
- 6.5% were classified as ongoing.

The dashboard brings together key performance indicators, expenditure trends, medication status, demographics and medication cost analysis.

---

👥 Dashboard 2 — Patient Segmentation & Utilisation

"Patient Segmentation Dashboard" (images/patient_segmentation.png)

This dashboard explores how medication utilisation and recorded expenditure vary across patient groups.

Patients were grouped according to their recorded medication episode volume.

Patient Segment Distribution

Segment| Patients| Percentage
High Utilisation| 511| 43.94%
Medium Utilisation| 223| 19.17%
Low Utilisation| 383| 32.93%
No Recorded Medication| 46| 3.96%
Total| 1,163| 100%

Average Recorded Cost Per Patient

Segment| Average Cost
High Utilisation| ~$20,000
Medium Utilisation| ~$5,300
Low Utilisation| ~$1,100

Key Findings

- High Utilisation was the largest patient segment, containing 511 patients.
- Approximately 44% of the patient population fell into this segment.
- Average recorded medication cost was highest among High Utilisation patients.
- The dashboard enables comparison of patient numbers, utilisation rates and expenditure across segments.

Higher utilisation and expenditure should not automatically be interpreted as inappropriate prescribing. Clinical complexity, chronic disease burden and long-term treatment requirements may contribute to these patterns.

The high-utilisation cohort may therefore warrant further investigation alongside relevant clinical information.

---

📈 Dashboard 3 — Medication Trends & Cost

"Medication Trends and Cost Dashboard" (images/medication_trends_cost.png)

This dashboard focuses on how medication expenditure and activity change over time.

The analysis incorporates:

- Monthly Medication Cost
- Annual Medication Cost
- Rolling 3-Month Cost
- Medication Activity Trends
- Month-on-Month Change
- Year-on-Year Change

Key Insight

The analysis identified periods of elevated expenditure and fluctuations throughout the reporting period.

The dashboard helps stakeholders identify when expenditure changed. However, it does not establish why those changes occurred.

Potential explanations include:

- Changes in medication volume
- Changes in medication mix
- Differences in treatment duration
- Population characteristics
- Synthetic data generation effects

Further investigation would be required before attributing expenditure changes to specific clinical or operational factors.

---

🔑 Overall Key Findings

1. Significant Recorded Medication Activity

The dataset contained 56,430 medication episodes and $73.91 million in recorded medication expenditure.

2. Most Patients Had Medication Activity

Of the 1,163 patients, 1,117 had at least one recorded medication episode, representing approximately 96% of the population.

3. High Utilisation Was Common

The High Utilisation segment contained 511 patients, representing 43.94% of the population.

4. Recorded Costs Varied Between Segments

Average recorded medication costs were highest among High Utilisation patients.

5. Expenditure Varied Over Time

Monthly, annual and rolling expenditure analysis revealed fluctuations that may warrant further investigation.

---

💡 Recommendations

Based on the findings, I would recommend:

1. Review High-Utilisation Cohorts

Prioritise high-utilisation patient groups for further review while considering underlying clinical complexity.

2. Investigate High-Cost Medications

Examine whether expenditure is influenced by medication cost, episode volume, treatment duration or clinical complexity.

3. Monitor Medication Cost Trends

Use monthly, annual and rolling analyses together to identify unusual expenditure patterns.

4. Introduce Clinical Context

Future analysis could incorporate condition burden, comorbidity profiles and treatment complexity to improve patient segmentation.

5. Improve Adherence Measurement

Where suitable data is available, introduce validated adherence measures such as:

- Proportion of Days Covered (PDC)
- Medication Possession Ratio (MPR)

---

🔒 Data Governance & Privacy Considerations

This project uses synthetic Synthea healthcare data. No real patient information was processed.

If this analysis were undertaken using real patient data within an NHS environment, additional governance, privacy and security controls would be required.

These would include:

- Data minimisation: Accessing only the information required for the analysis.
- De-identification and pseudonymisation: Protecting patient identities before analysis.
- Role-based access controls: Restricting access according to job responsibilities.
- Secure analytics environments: Using approved environments with appropriate encryption, monitoring and audit controls.
- Information governance compliance: Applying relevant requirements and principles, including UK GDPR, the Data Protection Act 2018, the NHS Data Security and Protection Toolkit and Caldicott Principles.
- Reporting controls: Applying aggregation and suppression where necessary to reduce re-identification risks.

HIPAA would also be relevant where applicable to US healthcare data.

---

⚠️ Limitations

Synthetic Data

The project uses synthetic Synthea healthcare data and does not represent the performance of a real healthcare organisation.

Descriptive Rather Than Causal Analysis

The dashboard identifies patterns and associations but does not establish causality.

Limited Clinical Adjustment

The analysis does not fully adjust for disease severity, comorbidities or treatment complexity.

Cost Interpretation

Recorded medication costs should not be interpreted as confirmed real-world savings opportunities without further clinical and financial validation.

---

🚀 Future Enhancements

Potential future improvements include:

- Condition burden analysis
- Comorbidity scoring
- Medication class categorisation
- Cost per treatment day
- Medication adherence analytics
- Predictive expenditure forecasting
- Clinical risk stratification
- Enhanced population health segmentation

---

📌 Key Takeaway

MedInsight demonstrates how Power BI, DAX, data modelling and healthcare analytics can be combined to explore medication utilisation, compare patient groups and identify expenditure trends.

The project translates healthcare data into interactive reporting that can support medicines optimisation, resource planning and further investigation.

The central lesson is that high medication utilisation and expenditure should be treated as signals for investigation rather than automatic evidence of inappropriate care.

---

🧰 Tools & Technologies

- Power BI
- DAX
- Power Query
- Data Modelling
- Star Schema
- Synthea Synthetic Healthcare Data
- Healthcare Analytics
- Time Intelligence
