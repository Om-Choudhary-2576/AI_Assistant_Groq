AI Assistant 🤖

A simple AI Assistant web application built with Flask and the Groq API.The application provides a web interface where users can enter questions and receive AI-generated responses using the llama-3.3-70b-versatile model.

🚀 Features

Simple and clean web-based AI assistant

Flask backend

Groq API integration

Uses the Llama 3.3 70B Versatile model

Environment variables for securely storing the API key

HTML/CSS frontend

POST endpoint for processing user questions

🛠️ Technologies Used

Python

Flask

Groq API

Llama 3.3 70B Versatile

HTML

CSS

python-dotenv

📁 Project Structure

AIASSISTANT/
│
├── static/
│   └── style.css
│
├── templates/
│   └── index.html
│
├── main.py
├── .env
├── .gitignore
└── requirements.txt

__pycache__/ and .env should not be uploaded to GitHub.

⚙️ Installation

1. Clone the repository

git clone https://github.com/your-username/AIASSISTANT.git
cd AIASSISTANT

2. Create a virtual environment (recommended)

Windows:

python -m venv venv
venv\Scripts\activate

macOS/Linux:

python3 -m venv venv
source venv/bin/activate

3. Install dependencies

pip install -r requirements.txt

🔑 Configure Groq API Key

Create a .env file in the project root:

GROQ_API_KEY=your_groq_api_key_here

Never upload .env to GitHub. The .gitignore file is configured to ignore it.

▶️ Run the Application

Run:

python main.py

Then open the local URL shown by Flask, usually:

http://127.0.0.1:5000/

🔄 How It Works

The user opens the AI Assistant web page.

The user enters a question.

The frontend sends the question to the Flask /ask endpoint.

Flask receives the question.

The backend sends the question to the Groq API.

Groq generates an AI response using the selected Llama model.

The response is returned to the frontend and displayed to the user.

🔐 Security

Store API keys in .env.

Do not hard-code API keys inside Python files.

Do not commit .env to GitHub.

Do not share your Groq API key publicly.

📌 API Endpoint

GET /

Loads the AI Assistant interface.

POST /ask

Accepts the user's question and returns the AI-generated response.

Example form field:

question=What is Artificial Intelligence?

🔮 Future Improvements

Add chat history and conversation memory

Add voice input and text-to-speech

Add user authentication

Add streaming AI responses

Add multiple AI model options

Improve responsive UI

Deploy the application online

👨‍💻 Author

Om Choudhary

B.Tech Computer Science Engineering

⭐ If you find this project useful, consider giving the repository a star!