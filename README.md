<div align="center">

<!-- Animated banner using capsule-render -->
![header](https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=PropVoice%20AI&fontSize=60&fontColor=fff&animation=twinkling&fontAlignY=35&desc=Voice-Powered%20Real%20Estate%20Scheduling%20Agent&descAlignY=58&descSize=18)

<br/>

<!-- Typing animation -->
[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=6366F1&center=true&vCenter=true&width=700&lines=Voice+%E2%86%92+AI+%E2%86%92+Booked+Appointment+%F0%9F%8F%A0;LangGraph+Multi-Agent+Orchestration;Google+Calendar+%2B+Retell+AI+%2B+Twilio;Built+by+Jayant+Yadav)](https://git.io/typing-svg)

<br/>

<!-- Badges -->
![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![LangGraph](https://img.shields.io/badge/LangGraph-Agent-FF6B6B?style=for-the-badge&logo=langchain&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-VM%20Deployed-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![License](https://img.shields.io/badge/License-GPL--3.0-green?style=for-the-badge)

</div>

---

## 🏠 What is PropVoice AI?

**PropVoice AI** is a fully autonomous real estate scheduling agent. A client calls, speaks their request, and — without any human intervention — the system finds matching properties, checks agent availability, and books a Google Calendar appointment with SMS confirmation.

Built with a **LangGraph multi-agent backend** and a **React chat widget**, it handles lead intake, property search, calendar scheduling, and voice/SMS/chat entry points — all in one pipeline.

> Built by **Jayant Yadav** · [jy8316600@gmail.com](mailto:jy8316600@gmail.com) · [GitHub](https://github.com/jayantyadav) · [LinkedIn](https://linkedin.com/in/jayantyadav)

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🎙️ **Voice Entry** | Clients call in via Retell AI — spoken requests trigger the full agent pipeline |
| 📅 **Auto Scheduling** | Google Calendar integration books showings and consultations automatically |
| 🏘️ **Property Search** | Natural language queries against a real estate SQL database |
| 💬 **Multi-Channel** | Voice calls + SMS (Twilio) + web chat widget — all routes to the same agent |
| 🔁 **Human-in-the-Loop** | Approval gates before sensitive appointment actions |
| 🤖 **Agentic AI** | LangGraph orchestrates specialized sub-agents that reason and act autonomously |
| ☁️ **Azure Deployed** | Backend LLM (Ollama + Gemma 2) self-hosted on Azure VM |
| 🕐 **24/7 Available** | No missed inquiries — the agent never sleeps |

---

## 🧠 Agent Architecture

```
__start__
    │
    ▼
main_agent  ◄─────────────────────────────┐
    │                                      │
    ├──► search_criteria_agent             │
    │         │                            │
    │         ▼                            │
    │    query_database                    │
    │         │                            │
    │         └──────────────────────────► │
    │                                      │
    ├──► appointment_agent                 │
    │         │                            │
    │         ▼                            │
    │    appointment_tools                 │
    │    (Google Calendar + Twilio SMS)    │
    │         │                            │
    │         └──► [human approval gate] ──┘
    │
    ▼
 __end__
```

The `main_agent` acts as a router — it interprets the user's intent (voice/chat/SMS) and delegates to either the **property search** branch or the **appointment scheduling** branch. Each branch has its own specialized agent and toolset.

---

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/-LangGraph-FF6B6B?style=flat-square&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/-LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![React](https://img.shields.io/badge/-React%2019-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/-Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Azure](https://img.shields.io/badge/-Azure%20VM-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Ollama](https://img.shields.io/badge/-Ollama%20%2B%20Gemma%202-000000?style=flat-square&logo=ollama&logoColor=white)
![Retell AI](https://img.shields.io/badge/-Retell%20AI-8B5CF6?style=flat-square&logoColor=white)
![Twilio](https://img.shields.io/badge/-Twilio%20SMS-F22F46?style=flat-square&logo=twilio&logoColor=white)
![Google Calendar](https://img.shields.io/badge/-Google%20Calendar-4285F4?style=flat-square&logo=googlecalendar&logoColor=white)
![ngrok](https://img.shields.io/badge/-ngrok-1F1E37?style=flat-square&logo=ngrok&logoColor=white)

</div>

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11+
- Node.js 18+
- Azure VM with Ollama installed (or any OpenAI-compatible endpoint)
- Retell AI account (for voice)
- Twilio account (for SMS)
- Google Calendar API credentials

### Backend Setup

**1. Clone the repo**
```bash
git clone https://github.com/jayantyadav/propvoice-ai.git
cd propvoice-ai
```

**2. Install Python dependencies**
```bash
pip install -r requirements.txt
```

**3. Set up environment variables**

Create a `.env` file in the root directory:
```env
OPENAI_API_KEY=your_key          # or Ollama endpoint
GOOGLE_CALENDAR_ID=your_cal_id
GOOGLE_CREDENTIALS_PATH=./credentials.json
RETELL_API_KEY=your_retell_key
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_PHONE_NUMBER=+1xxxxxxxxxx
```

**4. Set up the property database**

Download the [USA Real Estate Dataset from Kaggle](https://www.kaggle.com/datasets/ahmedshahriarsakib/usa-real-estate-dataset) and place it in `/data`:
```bash
python csv_to_sql.py
```

**5. Run the agent**
```bash
# Terminal mode
python main.py

# Local server with voice webhook
python -m uvicorn app-retell.server:app --reload
# In a separate terminal, start ngrok to expose the webhook:
./ngrok http 8000
```

---

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

**To use the chat widget in your own React app:**
```jsx
import ChatbotWidget from './components/chatbot-widget'

function App() {
  return (
    <div>
      <ChatbotWidget websiteId="your-website-id" />
    </div>
  )
}
```

> Update the WebSocket URL in `chatbot-widget.tsx` if your backend is hosted remotely.

---

### ☁️ Azure Deployment (Self-Hosted LLM)

This project runs the LLM locally on an **Azure VM** using Ollama instead of a paid API:

```bash
# On your Azure VM
curl -fsSL https://ollama.com/install.sh | sh
ollama pull gemma2
ollama serve

# Point your .env to the Ollama endpoint
OLLAMA_BASE_URL=http://<your-azure-vm-ip>:11434
```

This keeps inference costs near-zero and gives you full control over the model.

---

## 📁 Project Structure

```
propvoice-ai/
├── backend/
│   ├── main.py               # Entry point — terminal chat mode
│   ├── graph.py              # LangGraph agent graph definition
│   ├── agents/
│   │   ├── main_agent.py     # Router agent
│   │   ├── search_agent.py   # Property search sub-agent
│   │   └── appointment_agent.py  # Calendar booking sub-agent
│   ├── tools/
│   │   ├── calendar_tools.py # Google Calendar API integration
│   │   ├── database_tools.py # SQL property lookup
│   │   └── sms_tools.py      # Twilio SMS
│   ├── app-retell/
│   │   └── server.py         # Retell AI voice webhook server
│   ├── csv_to_sql.py         # Data setup script
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   └── components/
│   │       └── chatbot-widget.tsx
│   ├── package.json
│   └── tailwind.config.js
├── data/                     # Place Kaggle dataset here
└── README.md
```

---

## 🔄 How a Voice Call Works (End-to-End)

```
Client calls Retell AI number
         │
         ▼
Retell AI transcribes speech → sends to FastAPI webhook
         │
         ▼
main_agent receives text intent
         │
    ┌────┴────┐
    │         │
    ▼         ▼
Property   Appointment
Search     Request
    │         │
    ▼         ▼
SQL query  Check Calendar
    │      availability
    │         │
    └────┬────┘
         │
         ▼
Response streamed back to Retell AI → spoken to caller
         │
         ▼
(If booking) → Google Calendar event created
         │
         ▼
Twilio SMS confirmation sent to client
```

---

## 🤝 Contributing

Contributions are welcome. Please open an issue first to discuss what you'd like to change, then submit a pull request.

---

## 📬 Contact

**Jayant Yadav**
- Email: [jy8316600@gmail.com](mailto:jy8316600@gmail.com)
- GitHub: [github.com/jayantyadav](https://github.com/jayantyadav)
- LinkedIn: [linkedin.com/in/jayantyadav](https://linkedin.com/in/jayantyadav)

---

## 📄 License

This project is licensed under the **GNU General Public License v3.0**. See [LICENSE](./LICENSE) for details.

---

<div align="center">

![footer](https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer&animation=twinkling)

**⭐ If this project helped you, please star the repo!**

</div>