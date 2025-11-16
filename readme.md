Steps to run the app

1. Setting up venv
   a. Navigate to the working directory
   b. Create a virtual python environment
   • cd <DIRECTORY_LOCATION>
   • py -3.12 -m venv venv
   • venv\Scripts\activate
   In case of issues: Execute “Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass”
   • pip install -r requirements.txt
   • pip install ipykernel
2. Running the web application on streamlit and flask
   a. Start the backend server -flask in a command prompt terminal
   • cd <ENV_LOCATION>
   • venv\Scripts\activate
   • cd <DIRECTORY_LOCATION>/backend
   • python run app.py
   • Ensure to update .env with new credentials
   b. Start the frontend server in another terminal
   • cd <ENV_LOCATION>
   • venv\Scripts\activate
   • cd <DIRECTORY_LOCATION>/frontend
   • streamlit run app_ui.py
   • In browser open http://localhost:8501/ to access application

![alt text](image.png)
