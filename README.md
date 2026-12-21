# Scam Email Checker (n8n + Gemini AI)

An n8n workflow that uses Gemini AI to score emails for phishing.

## How it works
1. Reads new emails from Gmail every morning
2. Cleans each email (sender, subject, body)
3. Gemini gives a scam risk score from 0 to 10, with a reason
4. If the score is above 5, a SCAM WARNING email is sent

Flow: Gmail -> Code -> Gemini -> Filter -> Gmail alert

## Tools
n8n, Gmail API, Google Gemini API

## How to use
1. Import scam-checker.json into n8n (menu, Import JSON)
2. Add your own Gmail and Gemini credentials
3. Set your own alert email address

## What I learned
- Writing a strict JSON schema for AI output
- Handling free-tier API rate limits
- Keeping credentials out of the repo
