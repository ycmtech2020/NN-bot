# Neural Ninja — RAG Chatbot (NiceGUI + LangChain)

A NiceGUI web app that lets users upload a document (PDF/TXT/CSV) and chat with an agent backed by a Retrieval-Augmented Generation pipeline using LangChain, Chroma, and OpenAI-compatible endpoints. [attached_file:2][attached_file:3]

## Features
- Web chat UI built with NiceGUI, including message bubbles, a spinner, and a clear-chat button. [attached_file:2]
- Document upload flow that builds a per-client RAG agent keyed by ui.context.client.id. [attached_file:2]
- Supports PDF (pypdf), TXT, and CSV ingestion; CSV is converted to plain text lines for retrieval. [attached_file:3]
- ReAct-style agent with a Tool that wraps a RetrievalQA chain over a Chroma vector store. [attached_file:3]

## Architecture
- UI routes defined with @ui.page, including '/aibot' for the chatbot interface. [attached_file:2]
- Frontend logic in chatbot.py; registers page, handles upload, shows spinner, maintains message state in app.storage.user, and normalizes outputs from different executors. [attached_file:2]
- Backend logic in ai_rag.py; builds LLM (ChatOpenAI), embeddings (OpenAIEmbeddings), splits text, indexes with Chroma, constructs RetrievalQA with a custom prompt, and exposes it as a Tool to a ReAct AgentExecutor with memory. [attached_file:3]
- A module import in main.py ensures the chatbot page is registered; adjust the import path depending on file layout. [attached_file:1]

## File Structure
- main.py — App entry point that imports the chatbot page module to register routes. [attached_file:1]
- chatbot.py — NiceGUI page at '/aibot' plus upload handling, chat rendering, and async invoke to the agent/chain. [attached_file:2]
- ai_rag.py — Model setup, text processing, vector store, RetrievalQA chain, Tool, and AgentExecutor orchestration. [attached_file:3]

## Prerequisites
- Python environment with packages listed in requirements.txt. [attached_file:2][attached_file:3]
- An .env file containing OPENAI_API_KEY used by ai_rag.py. [attached_file:3]

## Configuration
- Environment variables: place OPENAI_API_KEY in a .env file; load_dotenv() is called during startup. [attached_file:3]
- Model endpoints are currently hard-coded:
  - base_url: https://genailab.tcs.in
  - Chat model: azure/genailab-maas-gpt-4o
  - Embedding model: azure/genailab-maas-text-embedding-3-large
  Update these values directly in create_llm_and_embedding_models() if different endpoints or models are required. [attached_file:3]
- Tiktoken cache: ai_rag.py sets TIKTOKEN_CACHE_DIR to a Windows path; change this path or comment it out as needed for non-Windows environments. [attached_file:3]
- SSL verification is disabled in httpx.Client(verify=False); remove or change for production. [attached_file:3]

## Installation
1) Create and activate a virtual environment. [attached_file:2][attached_file:3]
2) pip install -r requirements.txt. [attached_file:2][attached_file:3]
3) Create a .env file at the project root with:
   OPENAI_API_KEY=sk-... [attached_file:3]

## Running
- Option A: Run via main.py to register pages and serve the app:
  python main.py [attached_file:1]
- Option B: Run chatbot.py directly; it calls run() under __main__ to start the server with the '/aibot' page:
  python chatbot.py [attached_file:2]
- After startup, open the '/aibot' route and upload a document to start chatting with the agent. [attached_file:2]

## How It Works (RAG)
- Uploaded document bytes are read and converted to text via PdfReader (PDF), UTF-8 decode (TXT), or CSV parsing joined into lines (CSV). [attached_file:3]
- Text is split with RecursiveCharacterTextSplitter and embedded with OpenAIEmbeddings; chunks are indexed in a Chroma vector store with a retriever. [attached_file:3]
- A custom domain prompt (healthcare discharge planning) is injected into a RetrievalQA chain, exposed as a Tool used by a ReAct agent with ConversationBufferMemory. [attached_file:3]
- The UI invokes agent_or_chain.invoke({"input": user_message}) and normalizes outputs across possible executors. [attached_file:2]

## Routes
- '/aibot' — primary chatbot interface (upload + chat). [attached_file:2]
- '/' — a page is defined in main.py; ensure the chatbot page module is imported so '/aibot' is registered. [attached_file:1]

## Notes and Caveats
- The import in main.py uses import front_end.chatbot; if files are at project root, change this to import chatbot or move chatbot.py under a front_end package directory. [attached_file:1]
- Chroma is created from documents without an explicit persist_directory; this session store is ephemeral for ad-hoc Q&A unless persistence is added. [attached_file:3]
- Error handling surfaces messages like "Upload failed.", "Please upload a document first.", and "Error during retrieval: ...", visible in the chat area and UI notifications. [attached_file:2]

## Customization
- To change the domain prompt or behavior, edit AGENT_PROMPT_PREFIX and the Tool description in ai_rag.py. [attached_file:3]
- To add CSV DataFrame reasoning, uncomment and complete the create_pandas_agent section and wire it in build_agent_or_chain_from_file. [attached_file:3]
