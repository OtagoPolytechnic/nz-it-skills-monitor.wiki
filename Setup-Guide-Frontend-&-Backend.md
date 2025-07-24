## This guide walks you through setting up the frontend & backend environment for local development.

# Front End

## Create the `.env` file in frontend root directly

copy paste this into the .env file

```
VITE_API_URL = http://127.0.0.1:5000
```

## Open the terminal

```
npm i
```

```
npm run dev
```

# Back End

## 1.  Create the `.env` File

copy paste this into the env:

```
DATABASE_URL=postgresql://database_owner:pYQiHTSRl52P@ep-steep-haze-a780lokd-pooler.ap-southeast-2.aws.neon.tech/database?sslmode=require
FLASK_APP=index.py
PIPENV_VERBOSITY=-1
SECRET_KEY='NZITSkillsMonitorApplication'
export GUNICORN_CMD_ARGS="--timeout 600"
```
 
```
ADMIN_USERNAME="admin"
ADMIN_PASSWORD="verylongadminpassword"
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
pip install -r requirements.txt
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
cd itjobscraper/itjobscraper
```
Step 5: Run the spider
```
scrapy crawl seekspider
```
