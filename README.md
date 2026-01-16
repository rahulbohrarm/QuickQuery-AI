# 🤖 QuickQuery-AI

QuickQuery-AI is a web-based intelligent chatbot built using **Flask** and **OpenAI’s API**.  
It allows users to ask questions and receive real-time AI-generated responses through a simple and interactive web interface.

---

## 🚀 Features

- 💬 AI-powered conversational chatbot  
- ⚡ Real-time responses using OpenAI API  
- 🌐 Web-based interface (HTML, CSS, JavaScript)  
- 🔁 Asynchronous communication using AJAX  
- 🔐 Secure API key handling (environment variables)  
- 🧑‍🎓 Beginner-friendly and academic-project ready  

---

## 🛠️ Tech Stack

- **Backend:** Python, Flask  
- **Frontend:** HTML, CSS, JavaScript, Bootstrap  
- **AI Model:** OpenAI API  
- **Version Control:** Git & GitHub  

---

## 📂 Project 
QuickQuery-AI/
│
├── app.py
├── README.md
├── .gitignore
├── .env (not uploaded to GitHub)
│
├── templates/
│ └── index.html
│
└── venv/ (virtual environment)

---

## ⚙️ How to Run This Project (Step-by-Step)

### 🔹 Step 1: Clone the Repository
```bash
git clone https://github.com/rahulbohrarm/QuickQuery-AI.git
cd QuickQuery-AI

### 🔹 **Step 2: Create Virtual Environment**
python -m venv venv

### 🔹 **Step 3: Activate Virtual Environment (Windows)**
venv\Scripts\activate

### 🔹 **Step 4: Install Required Dependencies**
pip install flask openai python-dotenv

### 🔹 **Step 5: Set Up OpenAI API Key**
OPENAI_API_KEY=your_openai_api_key_here

### 🔹 **Step 6: Run the Application**
python app.py

### 🔹 **Step 7: Open in Browser**

**Type a message and click Submit to chat with the AI.**

---

## 🧠 How It Works (Brief)

1.User enters a query in the browser
2.The frontend sends the query to Flask using AJAX
3.Flask forwards the query to OpenAI API
4.OpenAI generates a response
5.The response is returned and displayed on the web page

---

## 🔐 **Security Practices**

- API key stored using environment variables
- .env file excluded using .gitignore
- No sensitive data uploaded to GitHub

---

**📌 Learning Outcomes**

- Flask web development
- API integration
- Frontend–backend communication
- Secure credential handling
- Git & GitHub workflow

---

👩‍💻 Author

Rahul Bohra
GitHub: https://github.com/rahulbohrarm




