<div align="center">

# 🧠 LangChain-SQL-Chatbot

### Talk to Your Database — No SQL Required

A conversational AI chatbot that lets you query SQL databases using plain English. Powered by **LangChain SQL Agents** and **Groq LLM**, it translates natural language into SQL, executes it, and responds like a human analyst.

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![LangChain](https://img.shields.io/badge/LangChain-SQL%20Agent-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)](https://www.langchain.com/)
[![Groq](https://img.shields.io/badge/Groq-LLM-F55036?style=for-the-badge)](https://groq.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-D71F00?style=for-the-badge)](https://www.sqlalchemy.org/)
[![SQLite](https://img.shields.io/badge/SQLite-DB-07405E?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![MySQL](https://img.shields.io/badge/MySQL-DB-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](#-license)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Architecture](#-architecture)
- [Project Workflow](#-project-workflow)
- [Technologies Used](#-technologies-used)
- [Repository Structure](#-repository-structure)
- [Installation](#-installation)
- [Environment Variables](#-environment-variables)
- [Usage](#-usage)
- [Screenshots](#-screenshots)
- [Future Scope](#-future-scope)
- [Author](#-author)
- [License](#-license)
- [Acknowledgements](#-acknowledgements)

---

## 🚀 Overview

**LangChain-SQL-Chatbot** is an AI-powered application that bridges the gap between natural language and structured databases. Instead of writing complex SQL queries, users can simply ask questions like *"Which students scored above 90 in Mathematics?"* and receive accurate, human-readable answers — powered by a LangChain SQL Agent and a blazing-fast Groq LLM.

This project demonstrates practical skills in **LLM application development, agent-based reasoning, database integration, and full-stack AI product design.**

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🗣️ **Natural Language Querying** | Ask questions in plain English — no SQL knowledge needed |
| 🔄 **Dual Database Support** | Seamlessly switch between **SQLite** and **MySQL** |
| 🤖 **LangChain SQL Agent** | Intelligent, real-time SQL query generation and reasoning |
| ⚡ **Groq LLM Integration** | Ultra-fast inference for near-instant responses |
| 💬 **Interactive Streamlit UI** | Clean, chat-style interface for smooth user experience |
| 🕘 **Chat History Support** | Maintains conversational context across interactions |
| 🔒 **Secure Database Connections** | Credentials managed securely via environment variables |
| 👁️ **Read-Only SQLite Access** | Prevents accidental data modification |
| 🧩 **Real-Time SQL Reasoning** | Transparent, step-by-step agent reasoning process |
| 🔁 **Easy DB Switching** | Toggle between databases directly from the UI |

---

## 🏗️ Architecture

```
┌──────────────┐      ┌───────────────────┐      ┌──────────────────┐
│  User Input   │ ───▶ │ LangChain SQL      │ ───▶ │   Groq LLM        │
│ (Streamlit UI)│      │ Agent (Reasoning)  │      │ (Query Generation)│
└──────────────┘      └───────────────────┘      └────────┬──────────┘
                                                            │
                                                            ▼
┌──────────────┐      ┌───────────────────┐      ┌──────────────────┐
│  Natural      │ ◀─── │  LLM Response      │ ◀─── │   SQLAlchemy      │
│  Language     │      │  Generation        │      │   Query Execution │
│  Answer       │      │                    │      │  (SQLite / MySQL) │
└──────────────┘      └───────────────────┘      └──────────────────┘
```

The system follows an **agentic architecture** where the LangChain SQL Agent acts as the orchestrator — deciding what SQL to generate, executing it safely through SQLAlchemy, and passing results back to the LLM for natural language summarization.

---

## 🔄 Project Workflow

1. **User Input** — The user types a question in natural language via the Streamlit interface.
2. **Agent Analysis** — The LangChain SQL Agent parses and interprets the request.
3. **Query Generation** — The Groq LLM generates the appropriate SQL query.
4. **Query Execution** — SQLAlchemy executes the query against the connected database.
5. **Result Retrieval** — The database returns the raw query results.
6. **Response Generation** — The LLM converts raw results into a clear, human-readable answer.
7. **Display** — The final response is rendered in the Streamlit chat UI.

---

## 🛠️ Technologies Used

| Category | Technology |
|---|---|
| **Language** | Python |
| **Frontend / UI** | Streamlit |
| **AI Framework** | LangChain, LangChain Community |
| **LLM Provider** | LangChain Groq (Groq LLM) |
| **Database ORM** | SQLAlchemy |
| **Databases** | SQLite, MySQL |
| **Configuration** | Python Dotenv |

---

## 📁 Repository Structure

```
LangChain-SQL-Chatbot/
├── app.py                 # Main Streamlit application
├── student.db              # Sample SQLite database
├── requirements.txt        # Project dependencies
├── .env.example             # Example environment variable file
└── README.md                # Project documentation
```

---

## ⚙️ Installation

Follow these steps to set up the project locally:

**1. Clone the repository**
```bash
git clone <repo_url>
cd LangChain-SQL-Chatbot
```

**2. Create a virtual environment**
```bash
python -m venv venv
```

Activate it:
```bash
# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file in the root directory (see [Environment Variables](#-environment-variables) below).

**5. Run the Streamlit app**
```bash
streamlit run app.py
```

The app will be available at `http://localhost:8501` 🎉

---

## 🔑 Environment Variables

Create a `.env` file in the project root and add your Groq API key:

```env
GROQ_API_KEY=your_api_key
```

> 💡 **How to get your API key:** Sign up at the [Groq Console](https://console.groq.com/), generate a free API key, and paste it into your `.env` file. Never commit your `.env` file to version control — use `.env.example` as a template for collaborators.

---

## ▶️ Usage

1. Launch the app using `streamlit run app.py`.
2. Choose your database type — **SQLite** or **MySQL** — from the sidebar.
3. If using MySQL, enter your host, username, password, and database name.
4. Type a natural language question in the chat input, e.g.:
   - *"List all students who scored above 85 in Science."*
   - *"How many rows are in the students table?"*
   - *"What is the average marks per class?"*
5. View the agent's reasoning and the final natural language answer in the chat window.

---

## 🖼️ Screenshots

### Home / Chat Interface
*(Add screenshot here)*

### Database Selection
*(Add screenshot here)*

### Query Result Example
*(Add screenshot here)*

---

## 🔮 Future Scope

- [ ] 🐘 **PostgreSQL Support** — Extend database compatibility
- [ ] 🧠 **Conversation Memory** — Persistent multi-turn context awareness
- [ ] 🔐 **Authentication** — User login and session management
- [ ] 📊 **Query Visualization** — Auto-generate charts/graphs from results
- [ ] 🐳 **Docker Deployment** — Containerize for consistent environments
- [ ] ☁️ **Cloud Deployment** — Deploy on AWS / Azure / GCP / Streamlit Cloud
- [ ] 📑 **CSV/Excel Database Support** — Query flat files directly
- [ ] 🗄️ **Multi-Database Support** — Query across multiple databases simultaneously

---

## 👤 Author

**Prithvi Raj Mukhiya**
Final Year B.Tech, Electronics and Communication Engineering
Indian Institute of Information Technology (IIIT) Kota

**Interested Fields:** Machine Learning · Deep Learning · Generative AI · Large Language Models (LLMs) · NLP · MLOps · Data Science

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](#)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](#)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](#)

---

## 📜 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgements

- [LangChain](https://www.langchain.com/) — for the powerful agent framework enabling SQL reasoning
- [Groq](https://groq.com/) — for providing ultra-fast LLM inference
- [Streamlit](https://streamlit.io/) — for making beautiful data apps effortless to build
- [SQLAlchemy](https://www.sqlalchemy.org/) — for reliable and flexible database connectivity

---

<div align="center">

⭐ **If you found this project useful, consider giving it a star!** ⭐

</div>
