# 🚀 AI Research Scout — Autonomous Multi-Tool Research Agent

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-MVT_Architecture-092E20?style=for-the-badge&logo=django&logoColor=white)
![Groq](https://img.shields.io/badge/LLM-Groq_API_(GPT--OSS--120B)-F55036?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Production_Ready-10B981?style=for-the-badge)

**AI Research Scout** is a full-stack autonomous research assistant built with **Python** and **Django**. Powered by a custom **ReAct (Reason + Act) agentic loop** and the **Groq API**, the application dynamically plans queries, invokes live external tools (**Web Search**, **Wikipedia**, and **ArXiv**), verifies evidence to prevent hallucinations, and exports complete research trails into formatted PDF reports.

---

## ✨ Key Features

- **Custom ReAct Reasoning Engine:** Implements an iterative `Reason -> Tool Selection -> Observation -> Synthesis` loop with strict JSON-enforced routing and configurable step limits.
- **Multi-Source Autonomous Tooling:**
  - 🌐 **DuckDuckGo Web Search:** Retrieves real-time web articles, news, and current facts.
  - 📚 **Wikipedia API:** Fetches structured encyclopedic summaries and background context.
  - 🎓 **ArXiv API:** Queries peer-reviewed preprints, paper titles, authors, and abstracts.
- **Zero-Hallucination Guardrails:** Automatically evaluates retrieved evidence and explicitly reports when sources do not cover a requested topic rather than fabricating citations.
- **Transparent Agent Reasoning Logs:** Collapsible step-by-step execution trace beneath tool-assisted responses showing exact tools triggered, search queries used, and raw observations.
- **Multi-Turn Session Memory:** Maintains conversational context across follow-up queries using Django session storage, complete with one-click session reset.
- **One-Click PDF Report Export:** Client-side report generation powered by `html2pdf.js` to export full research sessions and reasoning traces into clean PDF documents.
- **Modern Dark Glassmorphic UI:** Responsive SaaS-style interface crafted with custom CSS, Inter typography, and auto-scrolling chat containers.

---

## 🏗️ System Architecture

```text
AI Research Agent/
├── core/                       # Django project configuration & routing
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── agent_app/                  # Core AI Agent application
│   ├── templates/
│   │   └── agent_app/
│   │       └── dashboard.html  # Glassmorphic UI, reasoning logs & PDF export
│   ├── utils.py                # ReAct loop, LLM orchestration & tool wrappers
│   ├── views.py                # Request handling & session chat persistence
│   └── urls.py                 # App-level URL routing
├── manage.py
├── requirements.txt
└── .gitignore

```

---

## 🛠️ Tech Stack

| Layer | Technology |
| --- | --- |
| **Backend Framework** | Python 3.11, Django (MVT Architecture) |
| **LLM Inference** | Groq API (`openai/gpt-oss-120b`) |
| **Research Tools** | `duckduckgo-search`, `wikipedia`, `arxiv` |
| **Frontend & UI** | HTML5, CSS3 (Glassmorphism), Vanilla JavaScript, Inter Font |
| **Report Export** | `html2pdf.js` (Client-side PDF rendering) |
| **State Management** | Django Server-Side Sessions |

---

## 🚀 Local Setup & Installation

### 1. Clone the Repository

```bash
git clone [https://github.com/](https://github.com/)<your-username>/<repo-name>.git
cd <repo-name>

```

### 2. Create & Activate Virtual Environment

**Windows (PowerShell):**

```powershell
python -m venv zohaib
zohaib\Scripts\activate

```

**macOS / Linux:**

```bash
python3 -m venv zohaib
source zohaib/bin/activate

```

### 3. Install Dependencies

```bash
pip install -r requirements.txt

```

*(Or install core packages directly: `pip install django python-dotenv groq duckduckgo-search wikipedia arxiv`)*

### 4. Configure Environment Variables

Create a `.env` file in the root directory and add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key_here

```

### 5. Run Migrations & Start Server

```bash
python manage.py migrate
python manage.py runserver

```

Open your browser and navigate to **`http://127.0.0.1:8000/`**.

---

## 💡 Example Prompts to Test

* **Academic Literature (ArXiv):** *"Find recent research papers on ArXiv about Large Language Models and Prompt Engineering."*
* **Real-Time Web Information:** *"Search the web for the latest breakthroughs in Agentic AI."*
* **Encyclopedic Lookup (Wikipedia):** *"Search Wikipedia for the history of neural networks."*
* **Follow-Up Reasoning:** *"Summarize the key takeaways from those papers in bullet points."*

---

## 👨‍💻 Author

**Zohaib Ahmed Khan**

*Aspiring Data Scientist & AI Engineer*


Isko GitHub repo mein **Add a README** par click karke paste kar dein (bas `<your-username>/<repo-name>` ko apne actual repo link se replace kar lena). Iske baad bataiye jab PythonAnywhere par deploy shuru karna ho!

```
