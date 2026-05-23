# Multi-Agent Marketing Campaign Generator using Google ADK

A multi-agent AI marketing workflow built using Google ADK and Gemini 2.5 Flash.

This project demonstrates how multiple AI agents can collaborate together to generate a complete marketing campaign brief for a product idea.

---

# Features
- Market research generation
- Marketing messaging strategy generation
- Ad copy creation
- Visual campaign suggestions
- Final campaign brief formatting
- Multi-agent orchestration workflow
- State sharing between agents

---

# Agents Used 
## 1. Market Researcher Agent
Performs market research based on the user’s product idea.
## 2. Messaging Strategist Agent
Creates core messaging and value propositions from market insights.
## 3. Ad Copy Writer Agent
Generates ad copy variations for different platforms.
## 4. Visual Suggester Agent
Suggests visual concepts and campaign creatives.
## 5. Formatter Agent
Combines all outputs into a structured marketing campaign brief.

---

# Tech Stack
- Python
- Google ADK
- Gemini 2.5 Flash
- VS Code

---

# Project Structure
```bash
marketing-agents-adk/
│
├── marketing_campaign_agent/
│   ├── agent.py
│   ├── instructions.py
│   ├── .env
│   └── __init__.py
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

# Installation
## 1. Clone the repository
```bash
git clone <your-repository-url>
cd marketing-agents-adk
```
## 2. Create virtual environment
### Windows
```bash
python -m venv .venv
.venv\Scripts\Activate.ps1
```
### Mac/Linux
```bash
python -m venv .venv
source .venv/bin/activate
```

---

# Install Dependencies
```bash
pip install -r requirements.txt
```

---

# Environment Variables
Create a `.env` file inside the `marketing_campaign_agent` folder.
Example:
```env
GOOGLE_API_KEY=your_api_key_here
GOOGLE_GENAI_MODEL=gemini-2.5-flash
```

---

# Run the Project
```bash
adk web
```
Then open:
```text
http://127.0.0.1:8000
```

---

# Example Prompt
```text
I have a coffee shop application for coffee chains like Espresso House. Help me create a marketing campaign.
```

---

# Workflow
```text
User Input
   ↓
Campaign Orchestrator
   ↓
Market Researcher Agent
   ↓
Messaging Strategist Agent
   ↓
Ad Copy Writer Agent
   ↓
Visual Suggester Agent
   ↓
Formatter Agent
   ↓
Final Marketing Campaign Brief
```

---

# Future Improvements
- Add real-time web search
- Add image generation
- Export campaign briefs as PDF
- Integrate external APIs
- Add frontend UI
- Add persistent memory

---

# Munikoti Rakesh
Built while learning multi-agent systems using Google ADK.