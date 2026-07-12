# ai-crm-hcp-module
The application utilizes an AI agent powered by LangGraph to handle 5 specific sales-related activities: Log Interaction: Automatically captures and summarizes conversation details, extracting key entities like HCP name, interaction summary, and follow-up date. Edit Interaction: Allows the user to modify previously logged interaction data. 

Setup InstructionsPrerequisites
Node.js (for React)
Python 3.10+ (for FastAPI)
A Groq API Key
Running the Backend
Navigate to the backend folder: cd backend
Create a virtual environment: python -m venv venv
Activate it: source venv/bin/activate (or venv\Scripts\activate on Windows)
Install dependencies: pip install -r requirements.txt
Set your environment variable: export GROQ_API_KEY='your_api_key_here'
Start the server: uvicorn main:app --reload
Running the Frontend
Navigate to the frontend folder: cd frontend
Install dependencies: npm install
Start the development server: npm start



