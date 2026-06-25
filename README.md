# Butterfly AI Chatbot

A simple Flask chatbot application powered by the OpenAI API.

## Repository
https://github.com/rakshitharakshiv159-rgb/chatbot

## Setup

1. Create a Python virtual environment:
   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```
2. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```
3. Copy `.env.example` to `.env` and set your OpenAI API key:
   ```powershell
   copy .env.example .env
   ```
4. Run the app:
   ```powershell
   python app.py
   ```

## Environment variables

- `OPENAI_API_KEY`: Your OpenAI API key.
- `FLASK_ENV`: Optional, e.g. `development`.

## Notes

- Do not commit `.env` to GitHub.
