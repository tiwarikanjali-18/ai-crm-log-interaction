# ai-crm-log-interaction
AI CRM – Log Interaction Screen

Objective

This system helps a sales representative record interactions with doctors using either a form or a chat interface. The AI processes the chat and converts it into structured data.

Features

Log Interaction
Edit Interaction
Summarize Interaction
Suggest Follow-up
View Interaction History
System Design

The screen has two parts:

Left: Form (Doctor name, date, notes, follow-up)

Right: Chat (AI processes natural language input)

Architecture

Frontend: React
Backend: FastAPI
AI Layer: LLM + LangGraph
Database: MySQL/PostgreSQL

AI Role

The AI understands user input, extracts key details, and automatically fills structured data fields.

Conclusion

This system simplifies interaction logging and improves efficiency using AI.
