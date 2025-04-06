# **Anson User Story**

## User Story 1: Login System with Role-Based Access

**As** a user,  
**I want to** log in as either a guest or admin,  
**So that** I can access pages relevant to my role and keep the admin area protected.

### Acceptance Criteria:
- Guest can view the Home and IT Jobs Screen pages.
- Admin is required to enter valid credentials to access the Admin dashboard.
- Admin credentials are securely stored using environment variables (`.env`).
- Login state is persisted during the session.

---

## User Story 2: View IT Jobs Overview on Home Page

**As** a general user,  
**I want to** see a dashboard-style Home page,  
**So that** I can get an overview of IT job trends in New Zealand.

### Acceptance Criteria:
- The page includes a list of top cities with job percentages (e.g., Auckland, Wellington).
- The page includes a basic skills bar chart showing what skills are most in demand.
- The layout is responsive and styled consistently with the app.

---

## User Story 3: Analyze Skills by Category on Dashboard

**As** a data-driven user,  
**I want to** view job skill requirements broken down into detailed categories,  
**So that** I can better understand what specific tools, languages, and soft skills are in demand.

### Acceptance Criteria:
- Categories include: Core Skills, Languages, Frameworks & Libraries, DevOps & Tools, Databases, and Testing & QA.
- Each category has its own bar chart with mock data for now.
- Charts are displayed in a vertically stacked layout for easy viewing.
- Charts will later be updated automatically from real scraping results.

---

## User Story 4 (Future): Trigger and Sync Job Scraping

**As** an admin user,  
**I want to** click a “Start Scraping” button,  
**So that** I can trigger data collection and have the Home and ITJobsScreen update with fresh data.

### Acceptance Criteria:
- Scraping is only allowed after admin login.
- A backend function runs to collect job data from Seek.com.
- Home and ITJobsScreen listen to data changes and update automatically.

---
