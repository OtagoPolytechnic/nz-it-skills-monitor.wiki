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

