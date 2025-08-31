# Engineers-Goals-Dashboard

**Problem Statement**
The Learning & Development (L&D) Team aims to view and manage annual goals submitted by engineers. Currently, all data is stored in raw Excel dumps, which limits usability and insights.
🧩 Objectives
Understand and structure the raw data.
Build a reporting layer to visualize and analyze goal submissions.
Automatically categorize free-text goal entries into predefined goal categories.
Generate actionable insights for L&D.
📈 Key Insights to Drive
Breakdown by Job Level and Job Level Groups
Analysis by Region, Department, and Goal Category
Support for Dynamic Filtering to explore data interactively
Its entirely textual data so creating trends and finding insights is not possible.
To address this issue we have created a dashboard and have used text analytics features.

**Solution Overview**
To address the challenge, we developed a Goals Dashboard that enables the L&D team to effectively analyze and manage PDP (Personal Development Plan) goals submitted by employees.
🧩 Key Features
Summarized View of Goals: The dashboard provides a comprehensive overview of employee goals, both at an aggregate level and filtered by various dimensions.
Dynamic Filtering: Users can interactively filter data by Job Level, Job Level Group, Region, Department, and Goal Category to uncover meaningful insights.
Job Level Mapping: Job titles have been mapped to standardized job levels for consistent analysis.
Interactive Visuals: All visuals, including keyword clouds and charts, are fully interactive. Selecting a word or visual element dynamically updates the rest of the dashboard.
Tooltips: Hover-enabled tooltips provide additional context and counts for each visual element.
🧠 Text Analytics & Categorization
Goal Keywords: A word cloud highlights the most frequently used terms in goal submissions, helping identify common themes.
Goal Categories: Goals are automatically categorized using a custom macro and Excel formulas, offering a clearer picture of goal distribution.
Goal Descriptions: Users can view the exact text submitted by employees for deeper understanding.

**Tools Used**
Power BI – For building interactive dashboards and visualizing goal insights.
Excel – For initial data exploration and transformation.
Word Cloud – To analyze and summarize free-text goal submissions.
Excel Formulas – Used for data cleaning, categorization, and quick calculations.

