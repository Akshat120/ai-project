---
name: simple-node-automation
description: A lightweight Node.js worker for automated tasks.
user-invocable: true
---

# 🤖 Project Overview
This is a Pure JavaScript Node.js project. It has **zero external dependencies**, meaning it does not require Python, C++, or complex build tools. It is designed to run fast and stay stable within the Antfarm environment.

# 🛠 How to Use This Skill
When I ask you to manage this project, follow these steps:

### 1. Setup (First time only)
If the project is new, simply run:
`npm install`
*(Note: Since we have no dependencies, this will be nearly instant and should not throw errors.)*

### 2. Running the Project
To start the automation or the server, run:
`npm start`

### 3. Checking Health
To see if the project is running correctly:
- Check if the process is active in the terminal.
- Look for a "Server running" message in the logs.

# 📋 Automation Rules for Antfarm
- **Keep Alive:** If this process stops unexpectedly, Antfarm should attempt to restart it.
- **Reporting:** If an error occurs, read the last 10 lines of the console output and summarize the issue for the user.
- **Independence:** Do not try to install any packages that require a C++ compiler (like sqlite3). Stick to the built-in Node.js modules.

# 📁 Important Files
- `server.js`: The main entry point for the automation.
- `package.json`: Contains the start scripts and project metadata.