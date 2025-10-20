<details>
<summary>Week 1 Date: 21/07/2025</summary>

# David Meeting Notes

- choose who will be front end and back end person
- improve the front end

## Week 1 Member Meeting Date: 21/07/2025
- improve heatmap
- api key from David and study the back end

</details>

<details>
<summary>Week 2 Meeting Date: 28/07/2025</summary>

# 📝 David Meeting Notes

## Ahmad

- **Remove Heatmap Toggle Button**  
  The standalone heatmap toggle button should be removed for simplicity.

- **Split Visual Section into Two Equal Parts**  
  - **Left:** Display the Heatmap  
  - **Right:** Display Graph/Chart  
  This layout improves visual clarity and content distribution.

- **Centralize Page Layout**  
  Ensure the entire page content is centered to enhance visual balance and user focus.

- **Unify Color Scheme**  
  Use a simplified, consistent theme across all graphs and charts for a more professional look.

## Anson

- **Study Backend Scraping Process**  
  Anson should understand how the backend scraping works and what data it retrieves.

- **Study the Pipelines**  
  Gain a clear understanding of backend data pipelines and flow.

- **Fix Admin "Start Scraping" Button**  
  Ensure the "Start Scraping" button on the Admin page triggers the backend scraping functionality correctly when clicked.


## 📌 Next Steps

- [ ] Ahmad to complete layout and styling revisions  
- [ ] Anson to verify backend trigger and document backend logic  
- [ ] Review progress during next team meeting 

</details>
<details>
<summary>Week 3 Meeting Date: 04/08/2025</summary>

# 📝 David Meeting Notes

## Tasks & Feedback

- **Implement Stop Button for Scraping**  
  A "Stop" button should be added to halt scraping.  
  Only data from **successfully completed scrapes** should be submitted to the database.

- **Display Last Scraping Timestamp**  
  The **Admin Page** should display the **date and time** of the last completed scraping session.

- **Frontend Template Integration**  
  Consider using a **template** to give the frontend a more **polished and professional appearance**.

- **Fix Salary Display**  
  Ensure **salary values** are extracted and rendered accurately.

- **Simplify Admin Password**  
  Update the admin panel password to a **simpler, more memorable version** (for testing/demo purposes).

- **Frontend UI Enhancement**  
  Focus on **refining visual design**, ensuring a **professional look and feel**, consistent with modern UI/UX standards.
- **Mobile-Friendly Navbar (Burger Menu)**  
  Add a **hamburger-style menu** to the navigation bar for mobile view to improve accessibility.

- **Responsive Charts and Layout**  
  Make sure that **charts, graphs, and visual elements** adjust correctly when the page is resized or viewed on different devices.

## 📌 Next Steps

- [ ] Add stop functionality and restrict database entries to completed scrapes  
- [ ] Show last scrape timestamp on Admin page  
- [ ] Apply frontend UI improvements using a template  
- [ ] Fix salary rendering  
- [ ] Update admin password  
- [ ] Finalize layout and styling polish  
- [ ] Implement responsive navbar (burger menu)  
- [ ] Make charts and layout fully responsive for different screen sizes

</details>

<details>
<summary>Week 4 Meeting Date: 11/08/2025</summary>

# 📝 David Meeting Notes

## Ahmad

- **Add Key Metrics at Top of Page**  
  Display important summary details (e.g., **Total Jobs**, **Average Salary**, and other key statistics) at the top of the homepage for quick insights.

- **Optimize Graph Layout**  
  - Replace the single large chart format with **2–3 columns of smaller graphs/bars** to use space more effectively.
  - This will allow multiple datasets to be visible at once without excessive scrolling.

- **Show Data Over Time on Home Page** *(Important)*  
  Include a graph or chart showing trends (e.g., job counts or salaries over time) directly on the home page.

- **Enhance Visual Aesthetics**  
  Improve the graphs section and overall color scheme for a cleaner, more modern, and professional appearance.

## Anson

- **Backend: Fix Salary Data**  
  Correct salary extraction and ensure accurate values are stored and displayed.

- **Store Scrape Date**  
  Save the date of each scraping session in the database so it can be used for overtime trend graphs or tables.

## 📌 Next Steps

- [ ] Ahmad to add summary metrics and improve graph layout/design  
- [ ] Ahmad to implement data-over-time visualization on the home page  
- [ ] Anson to fix salary extraction logic  
- [ ] Anson to ensure each scrape date is saved in the database  
- [ ] Final review of UI and backend updates before the next meeting  

</details>

<details>
<summary>Week 5 Meeting Date: 18/08/2025</summary>

# 📝 David Meeting Notes

## Ahmad

- **Overtime Chart Layout**  
  Adjust the **overtime chart** to take up half the page width.  
  Make it **switchable** between **location view** and **heatmap view** for better flexibility.




- **Rename Dashboard Metric**  
  Change the label **"IT Monitor"** to **"IT Skills Monitor"** for clarity and consistency.

- **Update Key Stats Source**  
  Ensure that all **summary metrics displayed at the top of the page** (e.g., Total Jobs, Average Salary) are calculated only from the **latest completed scrape**, not from cumulative/all scrapes.

## Anson
- **Navbar Improvements**  
  - Significantly refine the navbar styling and responsiveness.  
  - Ensure a cleaner, more modern look.  
  - Improve the dropdown menu functionality and appearance.

- **Horizontal Bar Graphs**  
  Update the current bar graph design so that bars are **horizontal** instead of vertical for improved readability.

## 📌 Next Steps

- [ ] Implement half-width overtime chart with toggle between location and heatmap views  
- [ ] Convert vertical bar graph to horizontal format  
- [ ] Improve navbar design and dropdown usability  
- [ ] Rename “IT Monitor” to “IT Skills Monitor” across the UI  
- [ ] Ensure key stats reflect only the most recent scrape data  

</details>

<details>
<summary>Week 6 Meeting Date: 25/08/2025</summary>

# David Meeting Notes

## Ahmad

- **Website Optimization (High Priority)**  
  The website is still taking too long to load. Improving performance and reducing load time should be treated as a top priority task.

- **Visualization Timeline**  
  No urgency for new visualizations — optimization takes precedence. Visual features can be rolled out later.

- **Job Over Time Chart**  
  Modify the job-over-time chart to occupy **half the page width**.  
  Add a new feature showing **jobs per scrape as bar charts** for clearer historical comparisons.

- **Summary Cards vs. Overall Database Trends**  
  Current discrepancy:  
  - **Summary Card** shows *Communication Skills* as most in demand.  
  - **Bar Chart** shows *Problem Solving* as the top skill.  
  This needs to be **discussed with David** since the difference arises because summary cards reflect **only the last scrape**, while bar charts reflect the **entire database**.

- **Word Cloud Enhancement**  
  Provide an option with a **better color scheme** for the word cloud to improve readability and aesthetics.

- **Heatmap Adjustment**  
  Resize the heatmap to be **smaller and more focused on New Zealand**.  
  Currently, there is too much wasted space on the left and right sides of the map.

## Next Steps

- [ ] Optimize page load performance (highest priority)  
- [ ] Adjust job-over-time chart and add jobs-per-scrape bars  
- [ ] Discuss summary card vs. overall trends discrepancy with David  
- [ ] Improve word cloud color scheme option  
- [ ] Resize heatmap to focus more tightly on NZ  

</details>

<details>
<summary>Week 7 Meeting Date: 01/09/2025</summary>

# 📝 David Meeting Notes

## Ahamd is missing

- **Job Over Time Layout Fix**  
  Adjust the **Job Over Time** chart so it only takes up **half the page width**.  
  Place the **Locations chart** directly next to it for better use of space and easier comparison.

- **Word Cloud Improvements**  
  Update the **Word Cloud color scheme** to better match the overall project design.  
  Reduce the **large gaps between words** to create a denser, more balanced layout.

- **Programming Language Filtering**  
  Refine the programming language data so that **SQL, HTML, and CSS** are filtered out.  
  These should not appear under **Programming Languages**, as they are not actual languages in this context.

## 📌 Next Steps

- [ ] Fix Job Over Time chart width and place Locations chart beside it  
- [ ] Improve Word Cloud color scheme and spacing  
- [ ] Filter out non-programming languages (SQL, HTML, CSS) from programming language data  

</details>

<details>
<summary>Week 8 meeting date:08/09/2025</summary>

# 📝 David Meeting Notes

## Tasks

- **Super Table for Averages**  
  Create a table that precomputes averages and other calculations so the website does not need to scan the full database on each refresh.  

- **Job Title & Company Placement**  
  Move the **Job Title** and **Company** charts higher on the page.  

- **Standardize Bar Chart Colors**  
  Ensure all bar charts use the same color scheme.  

- **Pie Chart Limit**  
  Cap the number of slices in pie charts and experiment with values to find what looks best.  

- **Word Cloud Expansion**  
  Increase the default word count limit in the word cloud to **20–30 words**.  

- **Job Title Chart Labels**  
  Add padding so long job names are not cut off.  

- **Recent Month Indicator**  
  Make it clear that Job Title and Company charts display **recent month data** only, not overall.  

## 📌 Next Steps
- [ ] Build and connect super table for averages  
- [ ] Reorder layout: bring Job Title and Company up  
- [ ] Apply consistent bar chart colors  
- [ ] Cap pie slices and test limits  
- [ ] Increase word cloud to 20–30 words  
- [ ] Add padding for Job Title labels  
- [ ] Show “Recent Month” note on Job Title & Company charts  

</details>

<details>
<summary>Week 9 Meeting Date: 15/09/2025</summary>

# David Meeting Notes

## Tasks

- **Entry-Level Job Chart**  
  Add a new chart specifically for entry-level job postings.

- **Fix Text Cut-Off**  
  Ensure text is not cut off in the **Top Job Title** and **Top Hiring Companies** charts.

- **Remove Duplicates in Charts**  
  Normalize data to merge duplicates (e.g., “pyhton” and “Python” should be counted as one).

- **Filter Out Irrelevant Items**  
  - Remove **CSS** and **HTML** from programming languages.  
  - Remove **Agile** from frameworks.  

- **Data Relevance Per Chart**  
  Ensure each chart only pulls data relevant to its category.

- **Optimize OpenAI Prompts**  
  Improve prompt efficiency in `seekscraper/utils/openai_requests.py` to lower API costs.

- **Deployment**  
  Use **Replit on GitHub** for deployment.

- **README Improvements**  
  Significantly expand and clarify the project README to make it easier for future students to understand.

## Next Steps

- [ ] Create and integrate Entry-Level Job chart  
- [ ] Fix label cut-off issues in Job Title and Company charts  
- [ ] Implement duplicate merging for chart data  
- [ ] Exclude CSS, HTML, and Agile from charts where irrelevant  
- [ ] Refactor chart queries to only use category-specific data  
- [ ] Refine OpenAI prompts for cost efficiency  
- [ ] Deploy project using Replit on GitHub  
- [ ] Rewrite and expand README for clarity and future use  

</details>

<details>
<summary>Week 11 Meeting Date: 22/09/2025</summary>

# 📝 David Meeting Notes  

## Tasks & Focus  

- **Continue Outstanding Week 9 Tasks**  
  All incomplete tasks from **Week 9** must be finalized before moving forward.  
  Prioritize functional fixes and data accuracy over new features.  

- **Entry-Level Jobs Chart**  
  Ensure the **Entry-Level Roles Chart** displays clean, readable labels without truncation.  
  Verify the data source correctly categorizes job titles as “entry level.”  

- **Duplicate and Relevance Fixes**  
  Confirm that **duplicate merging** and **irrelevant-term filtering** (CSS, HTML, Agile) are fully implemented across all charts.  

- **Chart Consistency Check**  
  Each chart must pull **only relevant category-specific data** to maintain accuracy and load efficiency.  

## 📌 Next Steps  

- [ ] Complete remaining Week 9 tasks (clean-up and data fixes)  
- [ ] Finalize Entry-Level Roles Chart labels and data source  
- [ ] Validate duplicate and irrelevant-term filter logic  
- [ ] Verify chart data integrity and relevance  

</details>

<details>
<summary>Week 12 Meeting Date: 29/09/2025</summary>

# 📝 David Meeting Notes  

## High Priority Fix  

- **⚡ Loading Time Optimization (Major Issue)**  
  The website still loads too slowly.  
  Implement a **“Super Table” approach** that pre-computes and stores summary data to eliminate heavy on-the-fly database queries.  

- **Super Table Design Requirement**  
  - Must mimic the structure of existing summary tables (e.g., Top Hiring Companies).  
  - Should contain only two fields: `name` and `number_of_jobs`.  
  - This will drastically reduce load times and improve server response efficiency.  

- **Performance Testing**  
  After implementing the Super Table, benchmark load times before and after optimization to verify improvement.  

## 📌 Next Steps  

- [ ] Build and connect Super Table with fields `name` and `number_of_jobs`  
- [ ] Integrate Super Table queries into dashboard metrics  
- [ ] Measure and document page load improvements  
- [ ] Ensure charts and summary cards load data from Super Table  

</details>

<details>
<summary>Week 13 Meeting Date: 06/10/2025</summary>

# 📝 David Meeting Notes  

## Tasks & Bug Fixes  

- **Chart Error Fixes**  
  Investigate and resolve any remaining chart errors. Focus on the **Average Salary per Scrape** graph that is currently throwing errors.  

- **Ongoing Load Time Issues**  
  Even after implementing Super Tables, the website is still slow. Profile the frontend and backend to identify remaining bottlenecks.  
  Consider caching mechanisms or additional data simplification if necessary.  

- **Chart Rendering and Display Fixes**  
  - **Salary Distribution Chart:** Ensure the date labels at the bottom are fully visible and not cut off.  
  - **Jobs Posted Over Time:** Fix date cut-off at bottom of chart.  
  - **Entry-Level Roles Chart:** Prevent chart labels from being truncated.  

- **UI Consistency**  
  Verify color scheme and font sizes across all charts for a uniform visual experience.  

## 📌 Next Steps  

- [ ] Debug and fix Average Salary per Scrape error  
- [ ] Recheck loading time improvements post-optimization  
- [ ] Fix label cut-off issues in all affected charts  
- [ ] Ensure consistent chart styling and readability  

</details>
