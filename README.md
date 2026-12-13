# ai-coaching-assistant
AI Coaching Assistant 
(v1.0)
A bubble web app that helps first-time managers prepare for difficult workplace conversations. 

Live app: https://manager-coach.bubbleapps.io/version-test

This is a prototype built by Briana Alejandre. The product is intended to assist in development, NOT to be used for hiring, promotion, discipline, or performance evaluation. 

Structure
Accept the consent statement and understand the terms
Choose a coaching activity and challenge; you can continue with a fictional practice scenario, or you may insert a specific scenario. 
Rate your confidence from 1 to 5 prior to receiving recommendations/guidance 
Review the coaching guidance 
Rate your confidence again, then submit feedback and add comments (optional) 

Do not enter names, ID numbers, or confidential employee details. 

Architecture: the app is built in Bubble. A Bubble workflow sends the scenario to an AI service (Microsoft Copilot) and shows the guidance. Consent, scenarios, responses, rating, and feedback are stored in the Bubble database. Managers have no user accounts. 

Environment variables: there is no local code, so there is no .env file. AI service credentials are configured in Bubble and are never stored in this repository.

Deployment 
Test in the Bubble development version
Confirm privacy rules and credentials 
Deploy to live from the Bubble editor. 
Test the live link in a private browser window
Tag the repository release as v1.0 
Change log 
V1.0 
Clearer consent wording and scenario instructions 
Fictional practice scenarios 
Labeled coaching results 
Human-oversight reminder and HR consultation section 
Testing 
Measure 		first pilot 		pilot rerun 
Total task time 	300 s 			218.8 s (27.1% lower) 

The first pilot had 5 testers. The rerun had 5 testers and measured  time only 

Privacy and safety 
Data is kept only during testing and deleted when the project ends 
Participants may request removal 
Records are intended for administrator access only
A minimum group size (n>5) for team reporting is not yet verified.
Known limitations 
Small test group 
Self-reported confidence does not measure management performance 
AI advice may be generic or biased 

Incident response: pause access, remove exposed data, rotate credentials, record the incident, fix and retest. 
