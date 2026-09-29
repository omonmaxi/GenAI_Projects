# Check which Python versions are installed
py -0p

# check the Python you're currently using
python --version

# check its location
where.exe python
which python

# create a python environment called "env"
python -m venv env

# to activate 
.\env\Scripts\Activate.ps1

# deactivate
deactivate

# to run the backend file 
python .\langgraph_tool_backend.py 

# to run the frontend (streamlit)
streamlit_frontend_threading_updated


##################################################################################################

## AI Chatbot with LangGraph and Streamlit

This project is a tool-enabled conversational AI chatbot built using **LangGraph, LangChain, and OpenAI** and deployed through **Streamlit Community Cloud**.

The chatbot uses a LangGraph-based agent workflow that allows the LLM to determine when external tools are needed to answer a user's request. It supports web search for current information, stock price retrieval through the Alpha Vantage API, and arithmetic calculations.

Conversation state is persisted using a SQLite-backed LangGraph checkpointer, allowing conversations to maintain context across multiple interactions and threads.

### Key Features

- **LLM-powered conversations** using OpenAI
- **Agentic tool calling** with LangGraph
- **Web search** using DDGS
- **Stock price retrieval** using the Alpha Vantage API
- **Calculator tool** for arithmetic operations
- **Conversation persistence** using SQLite and LangGraph checkpointing
- **Multi-thread conversation management**
- **Interactive frontend** built with Streamlit
- **Cloud deployment** using Streamlit Community Cloud

### Architecture

User → Streamlit UI → LangGraph Agent → OpenAI LLM → Tool Selection → External Tool/API → LLM → Response

LangGraph controls the workflow and routes requests between the LLM and available tools. When the LLM determines that a tool is required, LangGraph executes the appropriate tool and returns the result to the LLM to generate the final response.