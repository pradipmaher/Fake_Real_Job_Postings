# Fake_Real_Job_Postings
Fake vs Real Job Postings Analysis & Dashboard

📌 Project Overview

- Online job portals have seen a significant rise in fraudulent job postings, leading to financial loss and identity theft for job seekers.
This project focuses on identifying patterns and indicators that differentiate fake job postings from legitimate ones using structured job listing data and interactive dashboards.
- The project demonstrates an end-to-end data analytics workflow, including data cleaning, feature engineering, exploratory analysis, and Power BI dashboard design.


🎯 Objectives

- Analyze differences between fake and real job postings
- Identify behavioral and structural fraud indicators
- Build an interactive Power BI dashboard for easy insight generation
- Apply data validation and justification-based analysis


🗂 Dataset

- Source: Kaggle – Fake vs Real Job Postings Dataset
- Type: Structured + textual job listing data
- Key Columns Used:
    is_fake
    industry
    employment_type
    location
    telecommuting
    education_level
    required_experience_years
    has_logo
    salary_range
-  Note: Text-heavy columns were intentionally excluded from analysis due to limited variability and synthetic nature.


🛠 Tools & Technologies

- Microsoft Excel
    Data cleaning
    Validation
    Feature engineering

- Power BI
    DAX measures
    Interactive dashboards
    KPI & visual design

- GitHub
    Project documentation
    Version control


🧹 Data Cleaning & Preparation

- Key steps performed:
    Removed irrelevant and non-informative text-based features
    Validated categorical and numerical columns
    Created experience level buckets (Entry / Mid / Senior)
    Ensured consistency in binary indicators (fake, telecommuting, logo)
    Focused on structured metadata for reliable insights


📊 Dashboard Structure

📄 Page 1: Executive Overview
- Total Job Postings
- Fake vs Real Job Count & Percentage
- Fake Jobs by Industry
- Fake Jobs by Employment Type
- Salary Disclosure Comparison
- Purpose: High-level understanding of fraud distribution

📄 Page 2: Fraud Patterns & Risk Indicators
- Fake Jobs by Telecommuting (Remote vs Onsite)
- Fake Jobs by Experience Level
- Fake Jobs by Education Level
- Fake Jobs without Company Logo
- Metadata-driven KPIs highlighting fraud behavior
- Purpose: Explain why jobs are fake, not just how many


📈 Key Insights

- Fake jobs are more common in remote, contract, and internship roles
- A high percentage of fake postings lack company logos
- Fake postings often demand higher experience or education
- Certain industries show a consistently higher fraud concentration
- Structured metadata provides more reliable fraud indicators than text fields


💼 Business Impact

- This analysis can help:
    Job seekers identify risky job postings
    Recruitment platforms design fraud-flagging rules
    Organizations improve platform trust and safety
    Data teams build early warning fraud detection systems


✅ Project Justification

- Text analytics were excluded due to limited variation and synthetic data
- Analysis focused on validated, explainable indicators
- Dashboard split into two pages for clarity and usability
- Design choices aligned with real-world BI standards


📌 Conclusion

This project highlights a practical, data-driven approach to fraud detection using job posting metadata. It reflects strong skills in data validation, analytical thinking, and dashboard storytelling, making it suitable for internship evaluation, interviews, and portfolio presentation.
