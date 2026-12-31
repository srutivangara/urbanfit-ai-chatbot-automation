# UrbanFit Gym – AI Chatbot & Lead Generation Automation

## Project Overview

UrbanFit Gym is a demo fitness business website enhanced with an AI-powered chatbot and an automated free-trial enquiry collection workflow.

The project demonstrates how AI automation can improve customer support, answer frequently asked questions, collect potential customer enquiries, and store submitted information in Google Sheets.

## Objectives

- Build a professional gym website.
- Create an AI chatbot to handle common customer questions.
- Provide information about membership plans, facilities, and gym timings.
- Automate free-trial enquiry collection.
- Save confirmed customer enquiries automatically to Google Sheets.

## Tech Stack

| Tool | Purpose |
|---|---|
| Wix | Website creation |
| Botpress | AI chatbot development |
| Google Sheets | Enquiry data storage |
| Botpress Google Sheets integration | Automated data entry |

## Key Features

### 1. AI Customer Support
The chatbot answers customer questions about:
- Membership plans and pricing.
- Gym operating hours.
- Available facilities and services.
- Free-trial enquiries.

### 2. Free-Trial Enquiry Collection
The chatbot collects:
- Customer name.
- Phone number.
- Preferred visit day.
- Membership interest.

It summarizes the information and requests customer confirmation before submitting the enquiry.

### 3. Google Sheets Automation
After customer confirmation, the chatbot uses the Google Sheets integration to append the enquiry to a spreadsheet.

The spreadsheet records:
- Full Name
- Phone Number
- Preferred Visit Day
- Membership Interest
- Enquiry Status
- Date Received

### 4. Responsible Chatbot Behaviour
- Does not invent unavailable business information.
- Does not assume customer preferences.
- Respects customers who decline to share personal details.
- Does not claim a trial is booked before the gym team confirms it.

## Project Workflow

1. Customer visits the UrbanFit website.
2. Customer interacts with the AI chatbot.
3. Chatbot answers questions or identifies a free-trial enquiry.
4. Chatbot collects the required details one question at a time.
5. Customer reviews and confirms the information.
6. Botpress triggers the Google Sheets Append Values action.
7. The enquiry is saved as a new spreadsheet row.

## Screenshots

### Website Homepage
![UrbanFit Website](screenshots/website-homepage.png.png)

### Chatbot Interface
![Chatbot Interface](screenshots/chatbot-interface.png.png)

### Free-Trial Enquiry Workflow
![Free Trial Workflow 1](screenshots/free-trial-workflow-1.png.png)
![Free Trial Workflow 2](screenshots/free-trial-workflow-2.png.png)
![Free Trial Workflow 3](screenshots/free-trial-workflow-3.png.png)
![Free Trial Workflow 4](screenshots/free-trial-workflow-4.png.png)

### Google Sheets Automation
**Before enquiry:**

![Google Sheets Before](screenshots/google-sheets-before.png.png)

**After enquiry:**

![Google Sheets After](screenshots/google-sheets-after.png.png)

## Live Demo

Website: https://vangarasruti.wixsite.com/urbanfit

## Project Status

Completed as a learning and portfolio demonstration project.

## Disclaimer

UrbanFit Gym is a fictional demonstration business created for learning and portfolio purposes. The website, chatbot, and enquiry automation are not presented as a deployment for a real gym.

## Author

Created as part of my AI automation learning journey.
