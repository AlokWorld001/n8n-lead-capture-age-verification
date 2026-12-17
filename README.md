# Lead Capture, Age Verification & Welcome Email (n8n)

**Level:** Beginner (with dynamic expressions & error handling)

An automated n8n workflow that captures student demo class bookings through a built-in form, verifies their age dynamically, logs valid leads into Google Sheets, sends a welcome email, and alerts the admin immediately if any form error occurs.

## Workflow Preview
![Workflow Screenshot](./workflow-screenshot.png)

## Features
- **Built-in Form Trigger:** Collects Name, DOB, Email, Gender, and Message with required-field validation.
- **Dynamic Age Verification:** Automatically checks if the applicant is between **18 and 100 years old** using Luxon date expressions (`$now.minus(100, 'years')` & `$now.minus(18, 'years')`).
- **Google Sheets Integration:** Appends valid leads directly to a structured spreadsheet (`Name`, `DOB`, `Email`, `Gender`, `Message`, `submittedAt`, `formMode`).
- **Automated Welcome Email:** Sends an immediate confirmation/welcome email via SMTP to valid leads.
- **Error Handling & Admin Alerts:** Uses `onError: continueErrorOutput` on the trigger to notify the admin via email and show a clean error completion page to the user.

## Nodes Used
- `Form Trigger`
- `If` (Date & Time dynamic expressions)
- `Google Sheets` (Append row)
- `Send Email` (SMTP)
- `Form` (Completion pages for invalid DOB & errors)

## How to Use / Import
1. Download `workflow.json` from this repository.
2. In your n8n instance, open a new workflow → click the **three-dot menu (`...`)** → **Import from File** and select `workflow.json`.
3. Update the credentials for **Google Sheets (OAuth2)** and **SMTP**.
4. Replace `YOUR_GOOGLE_SHEET_ID` with your own Google Sheet ID and `your-email@example.com` with your sender/admin email.
5. Make sure your Google Sheet has these exact column headers:
   `Name | DOB | Email | Gender | Message | submittedAt | formMode`
6. Save and activate the workflow.
