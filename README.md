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