⸻
Daily Illini Onboarding Digitization
Adding to the Illini Media Central Backend to allow for a digital onboarding process 
⸻
Features
	•	Admin Page: For managers and copy editing chiefs to send out hiring agreements
	•	Forms Dashboard: Allows any Illini Media user to view and sign required forms
	•	SlackBot Notifications: Sends reminders to users who need to complete onboarding forms.
	•	Google Cloud Store Database: Holds all user agreements and tracks signing progress.
	•	Python Backend: Handles retrieving, managing, and updating agreement data for both managers and new hires.
⸻
Sequence Diagram
https://tinyurl.com/sequenceForOnboarding
 ⸻
Architecture
/frontend: HTML, JavaScript
/backend:  Python
/db:        Google Cloud Store
The backend connects to Firestore to fetch and update data, while the frontend dynamically renders HTML pages via Jinja templates.
⸻
Setup
No special setup required. Follow the Illini Media Central Backend setup instructions.
Once the central backend is running, the onboarding system integrates seamlessly as an added feature module.
⸻


Files Used

 ILLINIMEDIA-CENTRAL-BACKEND/
main.py
# Entry point; integrates the onboarding module and allows its functions to be registered


static/styles/
styles_forms_dashboard.css
# Contains the CSS that determines the layout and design for the onboarding frontend
 db/

employee_agreement.py
# Handles Firestore logic for employee agreements and provides helper functions to return contract data
 templates/

di_contract_automization_admin.html
# Admin page for managers and chiefs to manage and send contracts

di_contract_automization_dashboard.html
# Dashboard page for users to view and sign onboarding forms

 util/
employee_agreement_slackbot.py
# Sends Slack notifications to users who need to sign their agreements

 views/
contract_atomization.py
# Creates Python blueprints and renders the HTML templates

employee_agreement.py
# Contains backend API routes (GET/POST) for retrieving contracts, signing agreements,
# sending notifications, and fetching current user data


⸻

 API Documentation
Method | Endpoint | Description
GET	/employee-agreement/get-current-user	Returns the current user to ensure agreements are signed with the correct name
POST	/employee-agreement/send-notification	adds users to the employee database and sends Slack notifications to sign agreements
GET	/employee-agreement/get-pending-signatures	Retrieves all agreements that the current user still needs to sign or approve
POST	/employee-agreement/sign-agreement	Marks an agreement as signed and escalates it to the next required signer

⸻

Testing
	1.	Start up the Central Backend following the main README instructions.
	2.	Log in to the admin console.
	3.	Click Modify Tools.
	4.	For the URL section input the following URLs:
	•	Admin Page → /onboarding/admin
	•	Dashboard Page → /onboarding/dashboard
	5.	Return to the main page and use the new links to test each page’s functionality.

⸻

Credits
Contributors:
	•	Adithya Raman
	•	Cal Anderson
	•	Greg Benke
