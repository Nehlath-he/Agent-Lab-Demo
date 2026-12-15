# Agent Lab Demo — ShopSphere Agent Lab

An interactive, in-browser lab for AI agents in e-commerce customer support.

**Live demo:** https://nehlath-he.github.io/Agent-Lab-Demo/

| Tab | What you can do |
|---|---|
| 1 · LangChain | Chat with a single `create_agent` ReAct agent and watch its graph light up |
| 2 · LangGraph | A hand-built graph that **pauses for human approval** on refunds above ₹10,000 |
| 3 · Multi-agent | A supervisor routes work to Orders, Billing and Product specialists |
| 4 · MCP basics | Connect to an MCP server, call tools, read resources and see every JSON-RPC message |
| 5 · Compare | One request through every approach: LLM calls, tool calls and answers side by side |
| Code | The full Python + Streamlit project, with a one-paste installer |

The page runs a scripted demo agent in the browser (no API key, no backend). For real LLMs, run the Python app:

```bash
unzip agentic-support-lab.zip && cd agentic-support-lab
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Download the project: [agentic-support-lab.zip](agentic-support-lab.zip)

ShopSphere is a fictional store; all data is sample data.
