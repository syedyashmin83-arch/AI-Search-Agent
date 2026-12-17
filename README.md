<img width="1532" height="696" alt="image" src="https://github.com/user-attachments/assets/471fad48-50fd-4ee4-a79a-54753efb83fd" />AI Search Agent
An AI-powered Google Search Agent built using n8n and Google Gemini.
Features
- Accepts user questions through chat.
- Uses Google Gemini for AI-powered responses.
- Searches the internet using Google Search (SERP API).
- Uses Simple Memory to maintain conversation context.
- Provides answers to user queries.
Technologies Used
- n8n
- Google Gemini
- SERP API
- AI Agent
- Simple Memory
Workflow
Chat Trigger → AI Agent → Google Gemini + Simple Memory + Google Search.
Setup
1. Download the workflow JSON file.
2. Import it into n8n.
3. Configure your Gemini and SERP API credentials.
4. Execute the workflow.

## Workflow Architecture

![AI Search Agent Workflow](workflow.png)
