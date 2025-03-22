## This guide walks you through setting up the backend environment for local development.

## 1.  Create the `.env` File

In the `backend` directory, create a file named `.env` and paste the following content:

```env
DATABASE_URL=postgresql://postgres:admin@localhost:5432/postgres
FLASK_APP=index.py
PIPENV_VERBOSITY=-1
SECRET_KEY='NZITSkillsMonitorApplication'
export GUNICORN_CMD_ARGS="--timeout 600"

ADMIN_USERNAME="admin"
ADMIN_PASSWORD="verylongadminpassword"

OPENAI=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
```

## 2. Import the Database

## 3. Set Up Python Virtual Environment

Step 1: Navigate to the `backend` directory
Step 2: Create a virtual environment (if it doesn't exist)
```
py -m venv .venv
```
Step 3: Activate the virtual environment
```
.venv\Scripts\activate
```
Step 4: Install dependencies
```
pip install -r `requirements.txt`
```
Step 5: Save the current environment to `requirements.txt`
```
pip freeze > requirements.txt
```
Step 6: Run the development server
```
python index.py
```
## 4. Apply Database Migrations (open `another terminal`)
Step 1: Navigate to the backend directory again
Step 2: Activate the virtual environment
```
.venv\Scripts\activate
```
Step 3: Apply the migrations
```
flask db upgrade
```
Step 4: Navigate to the Scrapy spider directory
```
cd backend/itjobscraper/itjobscraper
```
Step 5: Run the spider
```
scrapy crawl seekspider
```
