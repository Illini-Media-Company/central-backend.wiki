# Daily Illini Onboarding Digitization

Digitized onboarding flow integrated into the Illini Media Central Backend, enabling a fully online hiring and agreement-signing process.

## Overview
This module extends the Illini Media Central Backend to support:
	•	Digital hiring agreements
	•	Centralized tracking of form completion
	•	Automated Slack reminders
	•	Manager/admin tooling for sending and managing agreements

## Features

### 	•	Admin Page
For managers and copy editing chiefs to send out hiring agreements.

### 	•	Forms Dashboard
Allows any Illini Media user to view and sign required forms.

### 	•	SlackBot Notifications
Sends reminders to users who still need to complete onboarding forms.

### 	•	Google Cloud Store / Firestore Database
Holds all user agreements and tracks signing progress.


### 	•	Python Backend
Handles retrieving, managing, and updating agreement data for both managers and new hires.


## Sequence Diagram

Full sequence diagram of the onboarding flow:

🔗 Sequence Diagram:
https://tinyurl.com/sequenceForOnboarding￼


## Architecture

ILLINIMEDIA-CENTRAL-BACKEND/

├── frontend     # HTML, JavaScript (Jinja-rendered templates)

├── backend      # Python (Flask / Blueprint-style views)\

└── db           # Google Cloud Store / Firestore

•	The backend connects to Firestore to fetch and update data.
•	The frontend uses Jinja templates to dynamically render HTML pages for:
	•	Admin contract management
	•	User onboarding dashboard


## Setup

No special setup required for this module beyond the standard Illini Media Central Backend configuration.
	1.	Follow the Illini Media Central Backend main README to start the backend.
	2.	Once the central backend is running, the onboarding system is available as an integrated feature module.


## File Structure

Within ILLINIMEDIA-CENTRAL-BACKEND/:
main.py
    # Entry point; integrates the onboarding module and registers its routes/blueprints

static/

└── styles/styles_forms_dashboard.css
    # CSS that defines layout and design for the onboarding frontend

db/

└── employee_agreement.py
    # Firestore logic for employee agreements
    # Helper functions to retrieve and update contract data

templates/

├── di_contract_automization_admin.html
│   # Admin page for managers/chiefs to manage and send contracts

└── di_contract_automization_dashboard.html
    # Dashboard page for users to view and sign onboarding forms

util/

└── employee_agreement_slackbot.py
    # Sends Slack notifications to users who need to sign agreements

views/

└── employee_agreement.py
    # Backend API routes (GET/POST) for:
    #   - Retrieving contracts
    #   - Signing agreements
    #   - Sending notifications
    #   - Fetching current user data
    # Creates Python blueprints and renders the HTML templates


## API Documentation

POST
/employee-agreement/send-notification
Adds users to the employee database and sends Slack notifications to sign agreements

GET
/employee-agreement/get-pending-signatures
Retrieves all agreements that the current user still needs to sign or approve

POST
/employee-agreement/sign-agreement
Marks an agreement as signed and escalates it to the next required signer


## Usage & Testing
	1.	Start up the Central Backend following the main project README.
	2.	Log in to the admin console.
	3.	Navigate to Modify Tools.
	4.	For the URL configuration, use:
	       •	Admin Page → /onboarding/admin
	       •	Dashboard Page → /onboarding/dashboard
	5.	Return to the main page and use the new links to:
	       •	Send test agreements
	       •	View pending agreements
	       •	Sign agreements as a test user
	       •	Verify Slack notifications (if configured)


## Credits

Contributors:
	•	Adithya Raman
	•	Cal Anderson
	•	Greg Benke
	•	Jacob Slabosz


