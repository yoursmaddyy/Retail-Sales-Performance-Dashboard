Retail Sales Performance Dashboard
Project Overview
This project delivers a comprehensive data analytics pipeline for a UK-based online retailer. It transforms 500,000+ raw transaction logs into actionable business intelligence, focusing on revenue optimization, customer segmentation, and operational efficiency.

The solution integrates Python for robust data preprocessing and Tableau for interactive visualization, providing stakeholders with a "Command Center" view of global performance.

Key Business Insights
Market Strategy: Validated the UK as the primary revenue driver (80%), while identifying Germany and France as high-potential targets for expansion.

Seasonal Forecasting: Detected a consistent Q4 revenue spike (November peak), signaling the need for Q3 inventory ramp-up.

Operational Optimization: Pinpointed 12:00 PM as the peak transaction hour, advising resource allocation adjustments for server capacity and support staff.

Product Portfolio: Revealed that low-cost volume drivers (e.g., "Party Bunting") outperform luxury items, guiding inventory purchasing decisions.

Repository Contents
St20345138_DAS7000_PORT1.ipynb: ETL & Analysis Pipeline. Python notebook handling data cleaning (IQR outlier removal), feature engineering, and statistical analysis.

St20345138_DAS7000_PORT1.twbx: Interactive Dashboard. Tableau workbook featuring a geospatial "Command Center" layout with dynamic global filtering.

St20345138_DAS7000_PORT1.pdf: Strategic Report. Executive summary detailing methodology, design rationale, and strategic recommendations.

St20345138_DAS7000_PORT1.pptx: Executive Presentation. Slide deck exporting key visualizations and narrative story points.

Tech Stack
Data Processing: Python (Pandas, NumPy).

Visualization: Tableau Desktop 2024.1, Seaborn, Plotly.

Data Source: UCI Machine Learning Repository - Online Retail.

Usage
Data Access: Download the dataset from the UCI link above.

Reproduction: Run the Jupyter Notebook to clean the data and generate the .csv output.

Visualization: Open the .twbx file to interact with the pre-built dashboard (cleaned data is embedded).