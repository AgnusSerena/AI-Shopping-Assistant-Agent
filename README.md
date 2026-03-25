# AI Shopping Assistant Agent

## Overview

The AI Shopping Assistant Agent is an automation-based AI system that helps users search products, compare prices, and recommend the best products based on user queries. The system integrates AI models, APIs, and automation workflows to create a smart shopping assistant.

## Features

* AI-based product search
* Price comparison across products
* Product recommendations
* Audio/file input processing
* Automated workflows using n8n
* API integrations
* Structured JSON responses

## Tech Stack

* n8n (Automation)
* OpenAI / LLM APIs
* Python
* REST APIs
* JSON
* GitHub
* Cloud / EC2 (Deployment)

## Project Structure

ai-shopping-assistant-agent/
│
├── workflow/
│   └── shopping-agent.json
├── prompts/
├── screenshots/
├── README.md
├── architecture.md

## How It Works

1. User sends a product query.
2. AI agent processes the query.
3. System searches product APIs.
4. Products are filtered and compared.
5. AI recommends the best product.
6. Results are returned to the user.

## How to Run

1. Install n8n
2. Import the workflow JSON file
3. Add API keys (OpenAI / product API)
4. Execute the workflow
5. Send a product query

## Example Queries

* "Find best headphones under 5000"
* "Compare iPhone and Samsung phones"
* "Recommend best laptop for programming"

## Future Improvements

* Add database for product history
* Add user login system
* Add web interface
* Add voice assistant
* Deploy on cloud

## Author

Agnus
