<<<<<<< HEAD
"# Reinsurance-Analysis" 
"# Statistics-Formulae" 
"# Statistics-Formulae" 
"# Statistics-Formulae" 
=======
<h1 align="center">Re Insurance Analysis</h1>

This project uses Power BI to analyze 21,000+ U.S. health insurance product rules (2013–2015). It highlights regulatory improvements, state-level differences, issuer concentration, and inclusivity trends. These factors directly affect how reinsurance companies evaluate risk pools, price contracts, and manage portfolio exposure.

Data Cleaning
1) Made the first row as headers
2) Converted the columns to appropriate data formats
3) Replaced the empty values in TwoParentFamilyMaxDependentsRule with the text 'Missing'
4) Replaced the empty values in DentalOnlyPlan with 'Not Specified'
5) Replaced the empty values in DomesticPartnerAsSpouseIndicator with 'Not Mentioned'
6) Replaced the empty values in SameSexPartnerAsSpouseIndicator with 'Not Mentioned'
7) Replaced the empty values in ProductId with 'Not Mentioned'
8) Replaced the empty values in StandardComponentId with 'Not Mentioned'
9) Replaced the empty values in EnrolleeContractRateDeterminationRule with 'Not Mentioned'
10) Replaced the empty values in SingleParentFamilyMaxDependentsRule with 'Not Mentioned'
11) Replaced the empty values in DependentMaximumAgRule with 'Not Mentioned'
12) Replaced the empty values in ChildrenOnlyContractMaxChildrenRule with 'Not Mentioned'
13) Replaced the empty values in MinimumTobaccoFreeMonthsRule with 'Not Mentioned'
14) Replaced the empty values in CohabitationRule with 'Not Mentioned'
15) Replaced the empty values in AgeDeterminationRule with 'Not Mentioned'
16) Replaced the empty values in MarketCoverage with 'Not Mentioned'
17) Replaced the empty values in DependentMaximumAgRule with 0
18) Replaced the empty values in DependentMaximumAgRule with 0
19) Converted the values in DependentMaximumAgRule to type number 

1. **KPI Metrics**
<img width="1031" height="118" alt="image" src="https://github.com/user-attachments/assets/3fcdb8be-561e-4f77-97fb-e1829eacb6a6" />

* Unique Products- **3035** :
There are a wide variety of insurance products in the market indicating strong competition. Insurers are targetting different market needs. This indicates a fragmented market. It indicates how different products add to risk complexity.

* Unique Issuers- **910** :
There are a variety of insurance companies in the market leading to stiff competition.

* Average Dependent Max Age- **23.41 years** :
Most plans allow dependents (children) to stay on a parent's plan till about 23 years of age. This matches healthcare policies in the US and how long insurers pay for family coverage.

* Plans Without Mention of Age- **7.90%** :
About 8% of products do not clearly mention the maximum dependent age. Missing data can create uncertainties in risk assessment.


2. **Charts**

* **Percentage of Plans Not Mentioning Dependent Age by Year**
  <img width="1738" height="782" alt="image" src="https://github.com/user-attachments/assets/2a70ae81-dcb6-4e62-9f49-1a1650a7a299" />
  <i>Insights</i>- Reporting quality improved over time. Today, data is much more reliable for analysis. Missing data percentage reduced from 31% in 2013 to 3% in 2015. This indicates an improvement in reporting.





* **Maximum Number of Dependents Allowed by State for Two Parent Family Policy**
  <img width="1655" height="797" alt="image" src="https://github.com/user-attachments/assets/2d0d80d4-a4ca-4953-84ad-a417196a6510" />
  <i>Insights</i>- Different states allow very different numbers of dependents. States like Florida, Wisconsin, Texas, etc allow higher dependent coverage. This shows how state rules can change the size of a family plan and the potential claims insurers may face. One can apply state specifying pricing to account for the variations in number of dependents state wise.




* **Domestic Partner Counted as Spouse?**
  <img width="1612" height="797" alt="image" src="https://github.com/user-attachments/assets/b90d4b8a-30a8-4ccc-9ac2-58a1350a97c3" />
  <i>Insights</i>- 75.21% people have their domestic partner as their spouse, 22.38% people don't have their domestic partner as their spouse, while the remaining 2.42% choose not to mention this detail. Most insurers now treat domestic partners the same as spouses. This shows an increase in inclusivity in product rules.





* **Domestic Partners With Dental-Only Plans**
    <img width="1746" height="800" alt="image" src="https://github.com/user-attachments/assets/37adac71-5f56-4be0-97f6-39acc2c49c23" />
    <i>Insights</i>- Many domestic partners only have dental coverage (32.77%), which shows growth in smaller, specialized plans. Almost one third of partners are convered under dental-only. This indicates demand for specialized health products pertaining to dental care.





* **Market Coverage Distribution**
    <img width="1572" height="777" alt="image" src="https://github.com/user-attachments/assets/f34f557d-89da-46e6-8738-5bc3db737bd4" />
    <i>Insights</i>- The market is split majorly between individual buyers and small groups.





* **Average Dependent Maximum Age by State**
    <img width="1276" height="720" alt="image" src="https://github.com/user-attachments/assets/134fe4ac-8a08-4f25-ab8c-115759a61481" />
    <i>Insights</i>- Florida, Oregon, New Mexico, Wisconsin, and Nevada set the highest average dependent age rules. This highlights state-level age regulations, which is important for reinsurers to understand when modeling family coverage risks.





* **Top 5 Issuers by Number of Products**
    <img width="1292" height="721" alt="image" src="https://github.com/user-attachments/assets/5a4087fc-41b0-4d5f-91e8-d7e5c891c749" />
    <i>Insights</i>- A few issuers dominate the market by offering a wide variety of products. This concentration indicates where the company might expect higher exposure or opportunities for reinsurance partnerships.





* **Products Allowing Same-Sex Partners**
    <img width="1282" height="732" alt="image" src="https://github.com/user-attachments/assets/8474c8cc-06b0-4e59-b707-798be8c6a3f6" />
    <i>Insights</i>- 76% of products allow same-sex partner coverage, showing strong inclusion trends. However, ~21% still exclude it, reflecting ongoing regulatory or cultural differences.





* **State Distribution of Products (Map Chart)**
    <img width="1433" height="782" alt="image" src="https://github.com/user-attachments/assets/0b7143ea-8593-48e8-937c-543c4ca2d6ca" />
    <i>Insights</i>- Texas, Wisconsin, and Ohio lead in product volumes, suggesting highly competitive state markets.




* **Number of Products by Year (2013 to 2015)**
    <img width="1280" height="717" alt="image" src="https://github.com/user-attachments/assets/e447470a-c32f-464a-a785-74ac80f2babe" />
    <i>Insights</i>- Strong growth: from ~950 in 2013 → 7,183 in 2014 → 12,952 in 2015. Indicates that the insurance market is increasingly rapidly.




  **Conclusion:**
  
  This project analyzed health insurance business rules data across multiple years, issuers, and states using Power BI. The insights highlight how policy structures vary by geography, issuer, and year, with trends such as:
  * Rapid growth in the number of products offered between 2013 and 2015.
  * State-level differences in dependent age rules and family coverage policies.
  * Increasing inclusivity with domestic partner and same-sex partner coverage.
  * Market concentration, where a few issuers dominate product offerings in key states.
These findings demonstrate how business rules and product structures influence risk pools, market exposure, and regulatory dynamics
>>>>>>> 2d1c2cb7ab9df7ec7e7cb5c4d5ac3a8c18dcc1e4
"# Statistics-Formulae" 
"# Statistics-Formulae" 
