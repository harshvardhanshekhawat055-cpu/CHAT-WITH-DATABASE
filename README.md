# CHAT-WITH-DATABASE
An n8n AI Agent workflow powered by GPT-4o-mini that lets you chat with a PostgreSQL database in natural language by inspecting schemas, generating SQL queries, and returning conversational answers.
# Chat with PostgreSQL Database (n8n)

An n8n AI Agent workflow that lets you query and explore a PostgreSQL database using natural language.

## How It Works

1. **Chat Trigger** receives a user question.
2. **AI Agent** (powered by `gpt-4o-mini` with **Chat History** memory) inspects available schemas/tables and column definitions using PostgreSQL tool nodes.
3. The agent generates and runs SQL via **Execute SQL Query** and summarizes the results.

## Setup

1. Import `Chat with Postgresql Database.json` into n8n.
2. Attach your **OpenAI** and **PostgreSQL** credentials (prefer a read-only DB user).
3. Open **Chat** to test, or activate the workflow to expose the chat endpoint.
