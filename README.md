# AI-Powered Expense Tracker with CFO Alerts

## Overview
This project is an AI-powered expense tracking system built using n8n, Telegram, Google Sheets, and Gemini/OpenAI. It allows users to log expenses using natural language through Telegram, automatically extracts structured data using AI, stores it in Google Sheets, and triggers alerts for high-value transactions.

## Features
- Natural language expense input via Telegram
- AI-based data extraction (vendor, amount, category, date)
- Automatic logging to Google Sheets
- Conditional logic for high expense detection
- Email alerts for expenses above a defined threshold
- Real-time Telegram confirmation messages

## Tech Stack
- n8n (workflow automation)
- Telegram Bot API
- Google Sheets API
- Gemini/OpenAI (for NLP parsing)
- Gmail API

## Workflow
1. User sends an expense message on Telegram  
2. AI parses the message into structured JSON  
3. Data is formatted using a Function Node  
4. Expense is stored in Google Sheets  
5. IF condition checks if amount > 500  
6. If true → Email alert is sent  
7. Telegram sends confirmation reply  

## Example Input
Zomato 600 food 


## Example Output (Structured Data)
```json
{
  "vendor": "Zomato",
  "amount": 600,
  "category": "food",
  "date": "2026-03-28",
  "confidence": 0.95
}

Google Sheets Columns
loggedAt
TelegramUserID
TelegramUsername
Vendor
ExpenseDate
Currency
Total
Tax
Category
Notes
Confidence
NeedsReview
MessageId
Over500
CFOEmailSentAt
Use Cases
Personal expense tracking
Small business expense monitoring
Real-time financial alerts
Automation-based bookkeeping
Setup Instructions
Create a Telegram bot using BotFather
Connect Telegram Trigger node in n8n
Add AI Agent node with structured prompt
Add Function Node for formatting data
Connect Google Sheets (Append Row)
Add IF Node (Total > 500)
Connect Gmail node for alerts
Add Telegram Send Message node for replies
Future Improvements
Summary command (/summary) for daily reports
Dashboard with charts and analytics
WhatsApp integration
Voice-based expense input
Multi-user support
Author

Shubham
AI/ML Engineer 
