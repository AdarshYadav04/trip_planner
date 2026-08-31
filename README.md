# Trip Planner

An AI-powered trip planning agent built with LangGraph that helps users plan their trips by searching for flights and gathering travel information.

## Features

- 🤖 **AI-Powered Planning**: Uses Groq's LLM to intelligently assist with trip planning
- ✈️ **Flight Search**: Integration with AviationStack API to search for real flights
- 🔍 **Web Search**: Tavily-powered web search for travel information and recommendations
- 💾 **Persistent State**: PostgreSQL backend for storing conversation history and state
- 🌐 **Web Interface**: FastAPI-based REST API for interacting with the planner
- 📍 **Multi-Airport Support**: Support for IATA airport codes across the globe

## Prerequisites

- Python 3.8+
- PostgreSQL database
- API Keys for:
  - [Groq](https://console.groq.com) - LLM
  - [Tavily](https://tavily.com) - Web search
  - [AviationStack](https://aviationstack.com) - Flight data
  - [Render PostgreSQL](https://render.com) (or your own PostgreSQL instance)

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd trip_planner
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory:
   ```
   GROQ_API_KEY=your_groq_api_key
   TAVILY_API_KEY=your_tavily_api_key
   AVIATIONSTACK_API_KEY=your_aviationstack_api_key
   DATABASE_URL=your_postgresql_url
   DEFAULT_ORIGIN_IATA=DAC
   ```

## Usage

Run the main application:
```bash
python main.py
```

Run tests:
```bash
python test.py
```

## Project Structure

```
trip_planner/
├── main.py                 # Main application entry point
├── test.py                 # Test suite
├── requirements.txt        # Python dependencies
├── tools/
│   ├── flight_tool.py     # AviationStack flight search integration
│   └── tavily_tool.py     # Tavily web search integration
├── README.md              # This file
└── LICENSE                # Project license
```

## Technologies Used

- **LangGraph**: Agentic workflow orchestration
- **LangChain**: LLM framework
- **Groq**: Fast LLM inference
- **FastAPI**: Web framework
- **PostgreSQL**: Database with LangGraph checkpointing
- **Tavily**: Web search API
- **AviationStack**: Flight data API

## Configuration

### Default Origin
By default, the planner uses Dhaka (DAC) as the origin airport. Modify the `DEFAULT_ORIGIN_IATA` environment variable to change this to your preferred location.

### Database
The application uses PostgreSQL with LangGraph's PostgresSaver for persisting conversation state. Ensure your `DATABASE_URL` includes SSL configuration.

## License

See [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

For more information or issues, please open an issue on the repository.