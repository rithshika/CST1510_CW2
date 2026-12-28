<div align="center">

# DATASET HEALTH CONSOLE

**A Streamlit-based application for exploring, managing, and analysing COVID-19 country data, with secure user authentication and an AI assistant.**

[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/built%20with-Streamlit-ff4b4b.svg)](https://streamlit.io/)

[Demo Video](https://app.clipchamp.com/consumer/editor?driveId=A75D52EEB8AA07A6&folderId=A75D52EEB8AA07A6%21sb9ac8078e2734ac8948d6257b0a9389b&itemId=A75D52EEB8AA07A6%21sd3603fdabf254937870426f35988a592) 

<img src="docs/screenshot-dashboard.png" alt="Dashboard screenshot" width="800">

</div>

---

## About
The Dataset Health Console is a web application developed for the CST1510 coursework. 
It allows users to explore, analyse, and manage COVID-19 data from different countries through an interactive Streamlit interface.
The application uses a dataset containing cases, deaths, recoveries, tests, population, and active cases. 
It also includes user authentication and an AI assistant to help users understand the data.
The data source is Disease.sh COVID-19 API.

## Features

- **Secure login** – registration and sign-in with bcrypt-hashed passwords
- **SQLite database** – tores user accounts and COVID-19 records.
- **Data page** –displays COVID-19 records and allows users to explore the dataset.
-**Dashboard** – presents data using metrics, charts and visualisations.
-**Manage records** – allows users to add, edit and delete dataset records.
-**AI assistant** – ask questions about the dataset using the Groq API.
-**Data loading** – loads the included CSV dataset into the database when required.

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python 3.11 |
| Web app | Streamlit |
| Database | SQLite |
| Security | bcrypt, Streamlit secrets |
| Data | pandas, requests |
| AI | *(Groq API)* |

## Getting Started

**Prerequisites:** Python 3.11+ and Git.

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python fetch_data.py               # download the data
python load_data.py                # load it into the database
streamlit run main.py
```

### Configuration

API keys are stored in `.streamlit/secrets.toml`. **Never commit this file.**

```toml
API_KEY = "your-key-here"
```

## Usage

1.Register a new account and log in using your username and password.
2.Open the Data page to explore COVID-19 records.
3.Visit the Dashboard page to view statistics, charts and visualisations.
4.Open the Manage page to add, edit or delete records.
5.Visit the Ask AI page to ask questions about the dataset.
6.Log out when you have finished using the application.

<img src="docs/screenshot-login.png" alt="Login page" width="400"> <img src="docs/screenshot-chat.png" alt="Chat AI page" width="400">

## Project Structure

```text
CST1510_CW2/
│
├── main.py
├── auth.py
├── fetch_data.py
├── load_data.py
├── requirements.txt
├── .gitignore
│
├── app_model/
│    ├── __init__.py
│    ├── ai.py
│    ├── db.py
│    ├── records.py
│    ├── schema.py
│    ├── session.py
│    └── users.py
│
├── DATA/
│    └── raw.csv
│
├── pages/
│    ├── 1_Data.py
│    ├── 2_Dashboard.py
│    ├── 3_Manage.py
│    └── 4_Ask_AI.py
│
└── tests/
     └── test_project.py
```

## Security

- Passwords are hashed using bcrypt instead of being stored as plain text.
-SQLite stores user accounts and dataset records.
-SQL queries use parameterised queries to help prevent SQL injection.
-API keys are stored using Streamlit Secrets and environment variables.
-Sensitive configuration files are excluded from GitHub using .gitignore.
-Login sessions are managed using st.session_state.

## Deployment 
Live Application:https://cst1510cw2-xmejwcg95wtmv87agxuwfk.streamlit.app/

To deploy on **Streamlit Community Cloud**:
1. Push the repository to GitHub.
2. Create a new app at [share.streamlit.io](https://share.streamlit.io) and select `main.py`.
3. Paste the contents of `secrets.toml` under *Settings → Secrets*.


## Author

**Rithshika Nallagorla** · Student ID: M01142575 · [GitHub](https://github.com/rithshika)
Built for **CST1510**, Middlesex University.
