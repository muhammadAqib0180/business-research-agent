# Business Research Agent

A LangGraph-based multi-agent system designed to act as a research assistant. It utilizes specialized agents (Clarity, Research, Validator, and Synthesis) to gather, validate, and summarize business data from the web.

## Architecture

- **Clarity Agent**: Assesses query specificity and uses a Human-in-the-Loop interrupt for ambiguous requests.
- **Research Agent**: Fetches company data using the Tavily Search API.
- **Validator Agent**: Evaluates the completeness of the research and triggers a retry loop if insufficient.
- **Synthesis Agent**: Generates the final coherent summary.

## Tech Stack
- Python
- LangGraph & LangChain
- Tavily Search API

*This project was created as an assessment for Synapse AI Solutions.*
