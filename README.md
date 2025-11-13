# Buy-Sell Agent

A LangChain and LangGraph-based agent that processes and compares buy-side and sell-side investment memos using vector embeddings and AI-powered analysis.

## Features

- **Document Processing**: Upload and embed buy-side and sell-side memos from text files
- **Vector Memory**: Uses ChromaDB with HuggingFace embeddings for semantic search
- **Graph-Based Workflow**: LangGraph-powered agent that:
  - Retrieves relevant information from buy-side memos
  - Retrieves relevant information from sell-side memos
  - Compares both sides to identify gaps and differences
  - Generates comprehensive investment memos with recommendations
- **AI-Powered Analysis**: Uses Azure OpenAI for intelligent comparison and memo generation

## Project Structure

```
buy_sell_agent/
├── buy_sell_agent/
│   └── buy_sell_agent.ipynb    # Main notebook with agent implementation
├── memory/
│   ├── buy_vector/             # Vector store for buy-side documents
│   └── sell_vector/             # Vector store for sell-side documents
├── test_docs/
│   ├── buy_side.txt            # Sample buy-side memo
│   └── sell_side.txt           # Sample sell-side memo
├── main.py                      # Entry point
├── pyproject.toml              # Project configuration
└── requirements.txt            # Python dependencies
```

## Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Priya123nshu/buy-sell-agent.git
   cd buy-sell-agent
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   Create a `.env` file in the root directory:
   ```env
   AZURE_OPENAI_API_KEY=your_api_key
   AZURE_OPENAI_ENDPOINT=your_endpoint
   AZURE_OPENAI_DEPLOYMENT_NAME=your_deployment_name
   AZURE_OPENAI_API_VERSION=your_api_version
   ```

## Usage

1. **Upload Documents**
   - Place your buy-side and sell-side memos as `.txt` files in the `test_docs/` directory
   - The agent will automatically process and embed them into vector stores

2. **Run the Agent**
   - Open `buy_sell_agent/buy_sell_agent.ipynb` in Jupyter
   - Execute the cells to:
     - Upload documents to vector stores
     - Query and compare memos
     - Generate investment analysis

3. **Query the Agent**
   ```python
   query = "Compare the revenue, EBITDA, and valuation assumptions between buy and sell side memos."
   response = app.invoke({"input": query})
   ```

## Technologies

- **LangChain**: Framework for building LLM applications
- **LangGraph**: Graph-based agent orchestration
- **ChromaDB**: Vector database for embeddings
- **HuggingFace**: Sentence transformers for embeddings
- **Azure OpenAI**: LLM for analysis and generation
- **Python 3.13+**: Programming language

## Requirements

See `requirements.txt` for the complete list of dependencies. Key packages include:
- langchain
- langgraph
- chromadb
- openai
- sentence-transformers
- pandas
- python-dotenv

## License

This project is open source and available under the MIT License.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

