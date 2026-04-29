For your final deliverable, you can copy and paste the content below into a file named DOCUMENTATION.md. This is written in professional technical documentation style, perfect for showing off your system design skills.

Technical Documentation: Automated Financial Insight Pipeline
1. System Architecture
This system is an autonomous agentic pipeline designed to transform static financial reports into dynamic, simplified insights. It utilizes n8n as the primary workflow orchestrator, managing the state and data flow between multiple services. The "intelligence" is powered by Google Gemini, which operates in two modes: an Agentic Researcher (using external tools) and a Content Simplifier. Real-time market validation is provided via the Alpha Vantage API.

2. Setup Requirements & Prerequisites
To deploy this workflow, the following credentials and configurations are required:

n8n Instance: Self-hosted or Cloud version.

Google Gemini API Key: Required for the AI Agent and LLM Chain nodes.

Alpha Vantage API Key: Required for the Custom HTTP Request tools to fetch market data.

Google Cloud OAuth2 Credentials: * Enabled APIs: Google Drive API, Google Docs API.

Client ID and Client Secret configured within n8n credentials.

Google Drive Structure: A dedicated folder named Insights_Folder must exist in the root directory.

3. Data Flow Logic
The pipeline follows a linear "Trigger-to-Delivery" model:

Ingestion: A Google Drive Trigger detects a new PDF upload.

Extraction: The Extract from File node converts PDF binary data into a machine-readable string.

Research (Agentic Loop): * The AI Agent identifies investment funds within the text.

It calls the search_symbol tool to find corresponding stock tickers.

It calls the get_stock_data tool to retrieve live daily price performance.

Transformation: The Insight Simplification LLM Node ingests the agent's technical output and rewrites it into conversational, jargon-free prose.

Packaging: * A Google Docs node creates a new document named after the original report.

A second Google Docs node appends the simplified insights into the document body.

4. Prompt Tuning & Customization
The behavior of the assistant can be modified by adjusting the following:

Increasing Technical Depth: To generate reports for professional investors, remove the "Avoid jargon" and "Use analogies" instructions from the Insight Simplification node.

Adjusting Tone: Change the "Coffee shop talk" instruction to "Formal Executive Briefing" for a more corporate feel.

Adding Data Sources: New tools (e.g., News APIs or Crypto price trackers) can be attached to the AI Agent node to expand the research scope without changing the core workflow structure.

5. Error Handling
503 Service Unavailable: The Gemini nodes are configured with a Retry on Fail policy (3 attempts, 5-second intervals) to handle temporary API demand spikes.

Invalid Tickers: If Alpha Vantage cannot find a specific fund, the agent is instructed to state that market data was unavailable rather than hallucinating prices.