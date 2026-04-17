# 🚀 Lead-to-Support Automation Workflow (n8n)

## 📌 Overview

This project is an **n8n automation workflow** that converts inbound leads into a structured support pipeline with validation, enrichment, routing, storage, and notifications.

The workflow demonstrates real-world automation concepts such as:
- Webhook-based data ingestion
- Data validation and spam filtering
- Lead enrichment
- Conditional routing
- Integration with external tools (Google Sheets, Gmail, Slack/Jira/Trello)
- Error handling with failure logging

---

## 🎯 Goal

To build an automation that:
- Receives lead data via webhook
- Validates and filters incoming data
- Enriches lead information
- Stores valid records
- Routes leads based on urgency
- Handles failures with proper logging

---

## 📥 Webhook Payload

The workflow accepts the following JSON structure:

```json
{
  "name": "string",
  "email": "string",
  "company": "string (optional)",
  "message": "string",
  "urgency": "high | normal",
  "product": "string"
}
