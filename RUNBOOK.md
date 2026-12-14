\# Runbook - Simple To-Do API



\## 1. Overview

This Runbook explains how to setup, run, deploy and fix the Simple To-Do API.

The API allows users to create, view, update and delete tasks.



Service Name: todo-api

Port: 3000

Base URL: http://localhost:3000



\## 2. Prerequisites

Before you start, make sure you have:

\- Node.js v18 or above

\- Git

\- A code editor (VS Code / Notepad)

\- 【entity-GitHub¦canonical\_name=GitHub】 account



Check Node version:

node -v



\## 3. Setup

Clone the project:

git clone https://github.com/YOUR-USERNAME/my-runbook.git

cd my-runbook



Install dependencies:

npm install



Create env file:

Copy .env.example to .env and fill your values.



\## 4. How to Run Locally

Start the API:

npm start



Or for development:

npm run dev



Test if it is working:

Open your browser and go to:

http://localhost:3000/tasks



You should see a list of tasks.



\## 5. API Endpoints

\- GET /tasks - Get all tasks

\- POST /tasks - Create a new task

\- GET /tasks/:id - Get one task

\- PUT /tasks/:id - Update a task

\- DELETE /tasks/:id - Delete a task



\## 6. How to Deploy

1\. Commit your changes

2\. Push to GitHub:

git push origin main

3\. Deploy to your server / hosting platform

4\. Set the environment variables on the server

5\. Restart the service



\## 7. Health Check

Check if the service is alive:

curl http://localhost:3000/tasks



If it returns tasks, it is healthy.

If it returns nothing or error, see Troubleshooting.



\## 8. Common Issues \& Fixes



\*\*Issue 1: Port already in use\*\*

Error: Port 3000 is already in use

Fix: Stop the other app using port 3000, or change PORT in .env to 3001 and restart.



\*\*Issue 2: npm install fails\*\*

Fix: Delete node\_modules and package-lock.json, then run npm install again.



\*\*Issue 3: API returns 500 error\*\*

Fix: Check the logs in the terminal, check your .env values, restart the API.



\*\*Issue 4: Cannot connect to GitHub\*\*

Fix: Check your internet, check your git remote with: git remote -v



\## 9. Rollback

If deployment fails:

1\. Go back to last working commit:

git log --oneline

git revert <last-working-commit>

2\. Push again:

git push origin main

3\. Restart the service



\## 10. Contact

Owner: Your Name

Escalation: Prof / Team Lead

