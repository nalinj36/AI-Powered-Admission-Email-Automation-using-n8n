# AI-Powered-Admission-Email-Automation-using-n8n
# AI-Powered Admission Email Automation using n8n

## About the Project

I built this project using n8n to automate admission-related email notifications. Whenever a new student admission is added to Google Sheets, the workflow automatically processes the student's details using Google Gemini AI and generates an email notification for the admission team.

The main idea behind this project is to reduce manual work and make it easier for the team to receive updates about new student admissions.

## How It Works

1. A student fills out the admission form.
2. The submitted admission details are automatically stored in Google Sheets.
3. n8n detects the new admission entry in the Google Sheet.
4. The student's details, such as name, gender, email and other admission information, are passed to Google Gemini AI.
5. Gemini generates an email based on the student's admission details.
6. n8n sends the generated email to the admission team through Gmail.

## Tools and Technologies Used

- **n8n** – Workflow automation
- **Google Forms** – Student admission form
- **Google Sheets** – Stores student admission details
- **Google Gemini AI** – Generates admission notification emails
- **Gmail** – Sends automated emails to the admission team

## Key Features

- Automatically detects new admission entries.
- Uses Google Gemini AI to generate email content.
- Sends admission notifications to the team.
- Reduces manual email-writing work.
- Connects multiple applications in a single workflow.

## Workflow Overview

Google Forms → Google Sheets → n8n → Google Gemini AI → Gmail → Admission Team

## Project Outcome

This project demonstrates how AI and workflow automation can work together to simplify everyday administrative tasks.

Instead of manually checking admission records and writing notification emails, the workflow handles the process automatically whenever a new admission is received.

## Future Improvements

- Add automatic admission confirmation emails for students.
- Include admission status tracking.
- Generate daily admission summaries.
- Add error notifications if an email fails to send.

## Author

Built as a practical AI Automation project using n8n and Google Gemini AI.
