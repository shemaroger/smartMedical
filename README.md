#  Smart Medical System - Backend (Django)

This is the backend for the **Smart Medical System**, built using **Django** and **Django REST Framework (DRF)**.  
It powers all the core features of the system — including authentication, user management, and API connections with the frontend.

---

## Requirements

Before you start, make sure the following are installed on your system:

- **Python 3.10+**
- **pip** (comes with Python)
- **Node.js and npm** (for the frontend)
- **Git** (optional but recommended)
- **VS Code** or any code editor of your choice

---

##  Setup Instructions

### 1️ Clone the Repository
Open **PowerShell** or **Command Prompt**, then run:
```bash
git clone https://github.com/yourusername/smartmedical.git
cd smart_medical
## open folder in VS code
## create terminal 
## run
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip freeze > requirements.txt


## if it does not work run
python -m pip install --upgrade pip
python -m pip install --upgrade django
python -m pip install djangorestframework
python -m pip install django-cors-headers



## for frontend go to the terminal 

npm install ## to install node_modeles if it does not work 
## run 
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
npm install
npm run dev



