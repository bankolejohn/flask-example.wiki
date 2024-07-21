# Introduction

## Project Overview:

Description:
The goal of this project is to utilize a GitHub bot to automate the deployment of an application as a Docker container on every pull request made to the repository. The bot will handle the entire deployment process, comment on the status of the deployment, and expose the container's URL using ngrok. This will be achieved through the integration of several tools including ngrok, Bash scripting, and JavaScript.

Objectives:

Automate Deployment: Automatically deploy the app in an isolated Docker container upon each pull request.
Real-Time Feedback: Provide real-time feedback by commenting on the status of the deployment.
URL Exposure: Expose the URL of the deployed container using ngrok.
Tool Integration: Seamlessly integrate ngrok, Bash scripts, and JavaScript to achieve the above goals.
Tools and Technologies
GitHub Bot: To automate deployment and comment on the status.
Docker: For containerizing the application.
ngrok: To expose the container's URL.
Bash Scripts: To manage the deployment process.
JavaScript: To facilitate bot operations and integrations.
Key Features
Automated Deployment: The GitHub bot initiates a deploy.sh script upon each pull request, building and running a Docker container for the app.
Status Reporting: The bot comments on the pull request with the success or failure status of the deployment.
URL Exposure: The bot uses ngrok to expose the container's URL and shares it in the pull request comments.
## Goals and Objectives: 

# Prerequisites 

# Setup Instructions

# Deployment Guide

# Monitoring & Logging

# Secuurity

# Testing

# Troubleshooting

# Appendicies

# Contributing
## Guidelines
## Code of Conduct

# Contact Information
## Team Members
## Support 

Welcome to the flask-example wiki!
Creating a GitHub Bot that deploys docker container when pull request is made. The bot also comments with the URL of the container using ngrok.

For this project, we will be using a simple python app

Make sure you have the latest version of Python installed

```bash
git clone <repo-url>
```

```bash
pip install -r requirements.txt
```

## Running The App

```bash
python main.py
```

## Viewing The App

Go to `http://127.0.0.1:5000`

## Run app as container

Write the dockerfile

Build your docker image 
```bash
docker build -t <image name> .
```

Run your container 
```bash
docker run -p 5000 -d <image name>
```

To run the app locally as a container, ensure you have your docker daemon running. You can use a tool like Docker Desktop

## Project Goal

Our goal here is to make GitHub bot run this app as a container on every pull request made to this repo. NOt only that, the Bot also passes a comment on the status of the deloyment and exposes the url of the container. We will be using a number of tools like Ngrok, Bash Script, Javascripts to achieve this.

### GitHub Bots: What and Why


What are GitHub bots?
Applications that runs automation on GitHub, using GitHub WebHooks and APIs.

What can bots do?
Many things: it can automatically respond to users, apply labels, close issues, create new issues, and even merge pull requests. Use the extensive GitHub APIs and automate your workflow!

Why use bots?
By automating your workflow, you can focus on real collaboration, instead of getting stuck doing boring housekeeping things.

How to create GitHub Bot?

To create GitHub bots using GitHub Apps, you can use the following frameworks:

Probot: A Node.js framework that simplifies building GitHub Apps. It provides a robust set of tools to handle GitHub webhooks and API interactions.

Octokit: GitHub's official SDK, available in multiple languages (JavaScript, Ruby, Python). It provides a straightforward way to interact with the GitHub API, suitable for building custom bots.

Hubot: A framework for creating bots, originally created by GitHub. While not exclusive to GitHub, it can be integrated to automate tasks within GitHub repositories.

GitHub CLI: You can script bot actions using GitHub's command-line interface, though it's less common for comprehensive bot development compared to other frameworks.

Each of these frameworks facilitates building and managing GitHub Apps, allowing you to automate and enhance your GitHub workflows effectively.
Our GitHub Bot was created using javascript with other dependencies. 
To learn more about creating GitHub bot, follow these links [Building a Github App](https://docs.github.com/en/apps/creating-github-apps/writing-code-for-a-github-app/building-a-github-app-that-responds-to-webhook-events) and [Making a GitHub Bot](https://www.geeksforgeeks.org/making-a-github-bot/)


In this project, we will be using GitHub Bot to initiate a bash script - deploy.sh
The bash script contains all our deployment process. Upon pull request, the Bot triggers or activates the script. 
LEt's have a look at our deploy.sh script

Purpose: Automates the process of building and running a Docker container, exposing it with ngrok, and providing a public URL.

Steps:
1. Generate a Random Port:
   - Finds an available port to avoid conflicts.

2. Build Docker Image:
   - Builds the Docker image for the specified repository and PR.

3. Run Docker Container:
   - Runs the container on the generated port.

4. Terminate Existing Ngrok:
   - Checks if ngrok is already running and terminates it if necessary.

5. Start Ngrok:
   - Starts ngrok to expose the Docker container port.

6. Retrieve Ngrok URL:
   - Fetches the public URL provided by ngrok for accessing the deployed service.

Our deploy.sh is a very pivotal part of this project. Without it, the Bot will not be able to perform its task. One significant point to note is that the scripts eliminates the need for GitHub actions. The script contains the workflow for the deployment process.

Let's look at other tools used for this project 

Ngrok*

*Purpose*: Exposes your local server (running in Docker) to the internet by creating a secure tunnel.

*Usage*:
- Ngrok is started by the deploy.sh script to forward requests from a public URL to your local Docker container.

*Configuration*:
- Ngrok uses a local API at http://localhost:4040/api/tunnels to provide the public URL.

### *3. GitHub Webhook*

*Purpose*: Sends HTTP POST requests to your server (running app.js) when specific GitHub events occur (e.g., PR opened or closed).

*Setup*:
1. *Webhook URL*: Set up the webhook in your GitHub repository settings to point to the URL provided by ngrok (e.g., http://example.ngrok.io/api/webhook).

2. *Events*: Configure GitHub to trigger the webhook on PR events.

### **4. GitHub Bot (app.js)**

*Purpose*: Listens for GitHub webhook events, handles PR events, and interacts with the GitHub API to comment on PRs.

*Key Functions*:
1. *Initialize Octokit*:
   - Configures GitHub App credentials and webhook secret.

2. *Handle PR Events*:
   - handlePullRequestOpened(): Deploys the container and comments on the PR with the deployment URL.
   - handlePullRequestClosed(): Comments on the PR when it is closed without merging.

3. *Middleware*:
   - Uses @octokit/webhooks to handle incoming webhook requests from GitHub.

4. *Server*:
   - Runs an HTTP server that listens for webhook events and processes them using the defined middleware.

*Environment Variables*:
- APP_ID: GitHub App ID
- WEBHOOK_SECRET: Secret used to validate webhook requests
- PRIVATE_KEY_PATH: Path to the GitHub App private key