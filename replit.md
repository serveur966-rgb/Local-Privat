# Email Sender - Replit Project

## Overview
This is a Flask-based email sender application that allows users to send bulk emails using the Resend API. The application provides a simple web interface for sending emails to multiple recipients defined in a text file.

## Recent Changes
- **October 26, 2025**: Initial setup for Replit environment
  - Configured port 5000 for Flask server
  - Installed Python 3.11 and dependencies (Flask 2.3.3, requests 2.31.0)
  - Created .gitignore for Python projects
  - Setup workflow for running the Flask application

## Project Architecture
- **Framework**: Flask 2.3.3 (Python web framework)
- **Frontend**: Static HTML/CSS/JavaScript in `templates/index.html`
- **Backend**: Flask API in `main.py`
- **API**: Resend email service
- **Port**: 5000 (Replit standard)
- **Host**: 0.0.0.0 (allows external access)

## Key Files
- `main.py`: Main Flask application with email sending logic
- `templates/index.html`: Web interface for the email sender
- `template.html`: HTML email template used for sent emails
- `recipients.txt`: List of email recipients (one per line)
- `requirements.txt`: Python dependencies

## Configuration Required
**CRITICAL**: The application requires a `RESEND_API_KEY` secret to be configured:
1. Go to Tools → Secrets in Replit
2. Add a new secret with key `RESEND_API_KEY`
3. Set the value to your Resend API key (starts with `re_...`)

Without this API key, the application will start but email sending will fail.

## How It Works
1. Users access the web interface at the deployed URL
2. They fill in the sender name (optional), sender email, and subject
3. The app reads recipients from `recipients.txt`
4. The app reads the email template from `template.html`
5. It sends the email to all recipients using the Resend API

## Security
- API keys are stored securely in Replit Secrets (not in code)
- No sensitive data is committed to the repository
- The application properly handles missing API keys with informative errors
