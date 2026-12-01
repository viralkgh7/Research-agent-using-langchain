# LangChain Multi-Agent Research System

A multi-agent research system built with LangChain and Google Gemini that autonomously searches the web, scrapes deep content, writes structured research reports, and critiques their quality.

<p align="center">
  <strong>🔬 Research Automation • 🤖 Multi-Agent Orchestration • 📝 Intelligent Report Generation</strong>
</p>

---

## 🌟 Features

- **Multi-Agent Architecture**: Four specialized agents/chains for searching, reading, writing, and critiquing
- **Automated Web Research**: Real-time web search powered by the Tavily API
- **Smart Content Extraction**: Multi-strategy web scraping (`trafilatura` → `readability-lxml` → `BeautifulSoup4` fallback)
- **AI-Powered Report Generation**: Synthesizes gathered research into structured Markdown reports
- **Quality Evaluation**: Built-in Critic chain that scores reports out of 10 with actionable feedback
- **Interactive UI**: Custom-styled Streamlit interface with live pipeline status and one-click `.md` report download

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────┐
│           Streamlit UI (app.py)                     │
│      Multi-Agent Research Assistant Interface       │
└──────────────────┬──────────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────────┐
│      Research Pipeline (pipelines.py)               │
│        Orchestrates multi-agent workflow            │
└──────────────────┬──────────────────────────────────┘
                   │
    ┌──────────────┼──────────────┐
    │              │              │
┌───▼───┐    ┌────▼─────┐   ┌───▼────┐
│Search │    │   Reader │   │ Writer │
│Agent  │    │   Agent  │   │ Chain  │
└───┬───┘    └────┬─────┘   └───┬────┘
    │             │             │
    │  ┌──────────▼─────────┐   │
    └─▶│  Tools Layer       │◀──┘
       │                    │
       │ • web_search       │
       │ • scrape_url       │
       │                    │
       └────────┬───────────┘
                │
            ┌───▼────────┐
            │ Critic     │
            │ Chain      │
            └────────────┘
```

### Agent Responsibilities

- **Search Agent**: Discovers recent, reliable web sources using Tavily
- **Reader Agent**: Selects the most relevant URL and extracts clean, readable content
- **Writer Chain**: Composes a structured research report (Introduction, Key Findings, Conclusion, Sources)
- **Critic Chain**: Evaluates the report, assigns a score out of 10, and lists strengths and areas to improve

---

## 🛠️ Technologies Used

| Technology | Purpose |
| :--- | :--- |
| **LangChain & LangGraph** | Multi-agent orchestration and chain management |
| **Google Gemini (`gemini-3.8-flash`)** | Language model powering all agents and chains (`langchain-google-genai`) |
| **Streamlit** | Interactive web UI with live pipeline tracking and `.md` export |
| **Tavily API** | Web search and information retrieval |
| **Trafilatura** | Primary article/blog content extraction |
| **Readability-lxml** | Secondary article extraction fallback |
| **BeautifulSoup4** | HTML parsing and final fallback extraction |
| **Python-dotenv** | Environment variable management |
| **Rich** | Terminal output formatting |

---

## 📋 Prerequisites

- Python 3.11 or higher
- Google Gemini API Key
- Tavily API Key

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone [https://github.com/viralkgh7/Research-agent-using-langchain.git](https://github.com/viralkgh7/Research-agent-using-langchain.git)
cd Research-agent-using-langchain
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:
- **Windows (PowerShell):** `.\venv\Scripts\Activate.ps1`
- **macOS / Linux:** `source venv/bin/activate`

### 3. Install Dependencies

```bash
pip install -r requirements.txt
pip install langchain-google-genai
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_gemini_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

Get your keys from:
- [Google AI Studio](https://aistudio.google.com/apikey)
- [Tavily API](https://tavily.com)

---

## 💡 Usage

### Run with Streamlit UI (Recommended)

```bash
streamlit run app.py
```

*(If `streamlit` is not on your PATH on Windows, run `python -m streamlit run app.py`.)*

Open `http://localhost:8501` in your browser, enter a research topic, and click **Run Research Pipeline**.

### Run via CLI

```bash
python main.py
```

Edit the `topic` variable in `main.py` to research different topics from the terminal.

---

## 📁 Project Structure

```
.
├── .gitignore                  # Excludes .env, caches, and logs
├── app.py                      # Streamlit web interface
├── main.py                     # CLI entry point
├── requirements.txt            # Python dependencies
├── README.md                   # Project documentation
│
└── src/
    ├── __init__.py
    ├── agents/
    │   ├── __init__.py
    │   └── agents.py           # Search, Reader, Writer, and Critic definitions
    ├── tools/
    │   ├── __init__.py
    │   └── tools.py            # web_search and scrape_url tools
    └── pipelines/
        ├── __init__.py
        └── pipelines.py        # Multi-agent pipeline orchestration
```

---

## 🔄 Workflow

1. **User Input**: Enter a research topic via the Streamlit UI or CLI
2. **Search Phase**: Search Agent queries the web via Tavily
3. **Reading Phase**: Reader Agent picks the top URL and scrapes deeper content
4. **Writing Phase**: Writer Chain synthesizes search results and scraped content into a structured report
5. **Review Phase**: Critic Chain reviews the report and generates a score (`X/10`) with feedback
6. **Output**: View raw agent outputs, read the final report, inspect critic feedback, and download the report as `.md`

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 🙏 Acknowledgments

- Built with [LangChain](https://langchain.com/)
- Powered by [Google Gemini](https://ai.google.dev/)
- Search powered by [Tavily](https://tavily.com)
- UI built with [Streamlit](https://streamlit.io/)