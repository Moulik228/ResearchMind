AI Multi-Agent Research System
A Streamlit-based research application that uses specialized AI agents to search the web, scrape relevant sources, generate a research report, and provide an automated quality review.

Features
Web search powered by Tavily
URL scraping with BeautifulSoup
Search agent for discovering relevant sources
Reader agent for extracting detailed webpage content
LLM-powered report writer
Critic agent for scoring and reviewing reports
Interactive Streamlit interface
Markdown report downloads
Command-line pipeline support

How It Works
Search Agent — Searches the web for recent and relevant information.
Reader Agent — Selects a useful URL and extracts its main text.
Writer Chain — Uses gathered information to create a structured research report.
Critic Chain — Reviews the report and provides strengths, weaknesses, and a score.

.
├── agents.py        # LLM configuration, agents, writer, and critic chains
├── app.py           # Streamlit web interface
├── pipeline.py      # Standalone command-line research pipeline
├── tools.py         # Web search and scraping tools
├── requirements.txt # Python dependencies
└── .gitignore

Requirements
Python 3.9 or newer
OpenAI API key
Tavily API key

Installation
git clone https://github.com/imsamir08/ai-multi-agents-research-system.git
cd ai-multi-agents-research-system
python -m venv venv
venv\Scripts\activate

Environment Variables
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key

Run the Web Application
streamlit run app.py
http://localhost:8501

Run from the Terminal
python pipeline.py
