
AI FLIGHT ASSISTANT
===================


An intelligent, conversational AI flight assistant that runs completely locally. This assistant is equipped with advanced tool-calling capabilities, allowing it to perform real-world actions like checking flight statuses, looking up weather conditions, and more, all wrapped in a sleek, user-friendly web interface.

FEATURES
--------
* 100% Local Processing: Powered by Ollama, ensuring your data never leaves your machine and you incur zero API costs.
* Tool Calling / Function Calling: The LLM intelligently decides when to trigger external tools to fetch real-time data instead of relying on static training data.
* Interactive Web UI: A seamless chat interface built with Gradio.

TOOL CALLING DETAILS
--------------------
The standout feature of this assistant is its ability to use "tools" (custom Python functions) to interact with external data sources. When you ask a question, the LLM analyzes the intent and, if necessary, outputs a structured request to call a specific tool. 

The assistant currently supports the following tools:
* get_flight_status(flight_number): Fetches real-time information about flight delays, departure/arrival times, and gate assignments.
* get_weather(location): Retrieves current weather forecasts for departure or destination cities to advise travelers appropriately.
* check_booking(pnr): Simulates a database lookup to retrieve ticket details and seat assignments.

Note: These tools can easily be integrated with live production APIs such as Amadeus, AviationStack, or OpenWeather.

POWERED BY OLLAMA (LOCAL LLM)
-----------------------------
This project uses Ollama to run Large Language Models locally. 
Using Ollama provides several major benefits for this project:
1. Privacy: User queries and personal flight details are processed entirely on your local machine.
2. Cost-Efficiency: No pay-per-token limits like you would find with cloud-based LLM APIs.
3. Flexibility: You can easily swap out the underlying model (e.g., Llama 3, Mistral, or specialized function-calling models) with a single command.

WEB UI BUILT WITH GRADIO
------------------------
The user interface is powered by the Gradio Python library. 

Gradio is an open-source framework that makes it incredibly fast to build and share web-based user interfaces for machine learning models and Python scripts. In this project, Gradio provides:
* A responsive, out-of-the-box chat interface.
* Built-in support for streaming text generation directly from the local Ollama model.
* The ability to easily share a public link to the assistant if you wish to expose it outside your local network.

GETTING STARTED
---------------

Prerequisites:
1. **Ollama (Local Setup):** [Download and install Ollama](https://ollama.com/) to run local models.
2. Pull a tool-calling capable model (e.g., llama3) by running: ollama run llama3
3. **Python Environment:** Python 3.8 or higher installed on your system.
4. **Jupyter Notebook:** To open and run the provided `.ipynb` file.

Install Dependencies
--------------------

**1. Clone the repository**
```bash
git clone https://github.com/Pranaysaha2/AI-flight-assistant.git
cd AI-flight-assistant
```
**2. Set up a Python Virtual Environment**
It is recommended to use a virtual environment to manage dependencies.
```bash
# Create the virtual environment
python -m venv venv

# Activate the virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

**3. Install Dependencies**
Install Jupyter and the required AI SDKs (e.g., `google-generativeai`, `ollama`).
```bash
pip install -r requirements.txt
```
*(Note: If you don't have a `requirements.txt`, you can manually install the packages using `pip install google-generativeai jupyter requests`)*

**4. Start Ollama and Pull a Model**
Make sure Ollama is running in the background. Open a terminal and pull the model you wish to use (for example, `llama3` or `mistral`).
```bash
ollama run llama3
```

Running the Assistant:
1. Open the main notebook file (e.g., `AI-flight-assistant.ipynb`).
2. Run the cells sequentially to initialize the models and start the automated conversation!

Open your web browser and navigate to http://localhost:7860 (or the URL provided in the terminal) to start chatting with your AI Flight Assistant!
