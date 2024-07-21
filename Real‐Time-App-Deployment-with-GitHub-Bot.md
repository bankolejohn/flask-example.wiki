# Introduction

## Project Overview:

### Description:
The goal of this project is to utilize a GitHub bot to automate the deployment of an application as a Docker container on every pull request made to the repository. The bot will handle the entire deployment process, comment on the status of the deployment, and expose the container's URL using ngrok. This will be achieved through the integration of several tools including ngrok, Bash scripting, and JavaScript.

#### GitHub Bots: What and Why


**What are GitHub bots?**
Applications that runs automation on GitHub, using GitHub WebHooks and APIs.

**What can bots do?**
Many things: it can automatically respond to users, apply labels, close issues, create new issues, and even merge pull requests. Use the extensive GitHub APIs and automate your workflow!

**Why use bots?**
By automating your workflow, you can focus on real collaboration, instead of getting stuck doing boring housekeeping things.

**How to create GitHub Bot?**

To create GitHub bots using GitHub Apps, you can use the following frameworks:

Probot: A Node.js framework that simplifies building GitHub Apps. It provides a robust set of tools to handle GitHub webhooks and API interactions.

Octokit: GitHub's official SDK, available in multiple languages (JavaScript, Ruby, Python). It provides a straightforward way to interact with the GitHub API, suitable for building custom bots.

Hubot: A framework for creating bots, originally created by GitHub. While not exclusive to GitHub, it can be integrated to automate tasks within GitHub repositories.

GitHub CLI: You can script bot actions using GitHub's command-line interface, though it's less common for comprehensive bot development compared to other frameworks.

Each of these frameworks facilitates building and managing GitHub Apps, allowing you to automate and enhance your GitHub workflows effectively.
Our GitHub Bot was created using javascript with other dependencies. 
To learn more about creating GitHub bot, follow these links [Building a Github App](https://docs.github.com/en/apps/creating-github-apps/writing-code-for-a-github-app/building-a-github-app-that-responds-to-webhook-events) and [Making a GitHub Bot](https://www.geeksforgeeks.org/making-a-github-bot/)


#### Objectives:

**Automate Deployment**: Automatically deploy the app in an isolated Docker container upon each pull request.
Real-Time Feedback: Provide real-time feedback by commenting on the status of the deployment.
**URL Exposure**: Expose the URL of the deployed container using ngrok.
**Tool Integration**: Seamlessly integrate ngrok, Bash scripts, and JavaScript to achieve the above goals.
### Tools and Technologies
**GitHub Bot**: To automate deployment and comment on the status.
**Docker**: For containerizing the application.
**ngrok**: To expose the container's URL.
**Bash Scripts**: To manage the deployment process.
**JavaScript**: To facilitate bot operations and integrations.
#### Key Features
**Automated Deployment**: The GitHub bot initiates a deploy.sh script upon each pull request, building and running a Docker container for the app.
Status Reporting: The bot comments on the pull request with the success or failure status of the deployment.
**URL Exposure**: The bot uses ngrok to expose the container's URL and shares it in the pull request comments.


# Prerequisites 

1. **deploy.sh Script**
2. *Ngrok*
3. *GitHub Webhook*
4. **GitHub Bot (app.js)**

### **1. deploy.sh Script**

*Purpose*: Automates the process of building and running a Docker container, exposing it with ngrok, and providing a public URL.

*Steps*:
1. *Generate a Random Port*:
   - Finds an available port to avoid conflicts.

2. *Build Docker Image*:
   - Builds the Docker image for the specified repository and PR.

3. *Run Docker Container*:
   - Runs the container on the generated port.

4. *Terminate Existing Ngrok*:
   - Checks if ngrok is already running and terminates it if necessary.

5. *Start Ngrok*:
   - Starts ngrok to expose the Docker container port.

6. *Retrieve Ngrok URL*:
   - Fetches the public URL provided by ngrok for accessing the deployed service.

### *2. Ngrok*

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


# Setup Instructions

1. GitHub Bot Setup
a. Creating the Bot
Create a New GitHub Account for the Bot:
Go to [GitHub](https://github.com/) and sign up for a new account dedicated to your bot.
Generate a Personal Access Token:
Go to Settings > Developer settings > Personal access tokens.
Generate a new token with appropriate scopes (e.g., repo, admin:repo_hook) and save it securely. This token will be used for authentication.
b. Bot Permissions
Grant Repository Access:

Invite the bot account to the repository where you want it to operate. Go to the repository’s Settings > Manage Access > Invite a collaborator, and invite the bot account.
Set Up Webhooks:

Go to Settings > Webhooks > Add webhook.
Set the payload URL to the URL where your bot will listen for events (e.g., a server you control).
Choose application/json as the content type.
Select events for the webhook to trigger on, particularly pull_request.
c. Bot Configuration
Clone the Repository:

Clone the repository locally where the bot scripts will reside.
Install Required Dependencies:

Ensure Node.js and npm are installed.
Install necessary packages (e.g., octokit, express) for handling GitHub API requests and server operations.
Create a Server Script:

Write a simple server script (e.g., using Node.js and Express) to listen for webhook events and trigger the deployment script.
javascript
```bash
// server.js
const express = require('express');
const bodyParser = require('body-parser');
const { exec } = require('child_process');
const app = express();
const PORT = process.env.PORT || 3000;

app.use(bodyParser.json());

app.post('/webhook', (req, res) => {
  const payload = req.body;
  if (payload.action === 'opened' || payload.action === 'synchronize') {
    exec('./deploy.sh', (error, stdout, stderr) => {
      if (error) {
        console.error(`Error: ${error.message}`);
        return;
      }
      if (stderr) {
        console.error(`Stderr: ${stderr}`);
        return;
      }
      console.log(`Stdout: ${stdout}`);
    });
  }
  res.sendStatus(200);
});

app.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`);
});
```

2. Local Development Setup
a. Environment Setup
Install Docker:

Follow the instructions to install Docker for your operating system.
Install ngrok:

Download and install ngrok from ngrok.com.
Authenticate your ngrok account: ngrok authtoken <your_auth_token>.
b. Configuration Files
Environment Variables:

Create a .env file to store environment variables used in your scripts.
makefile
```
GITHUB_TOKEN=your_github_token
NGROK_AUTH_TOKEN=your_ngrok_auth_token
GITHUB_API_URL=https://api.github.com/repos/your_username/your_repo
```
Script Configuration:

Ensure your deploy.sh script uses the variables from the .env file.
```bash
#!/bin/bash
set -a
source .env
set +a
```
Variables
```CONTAINER_NAME="my_app_container"
IMAGE_NAME="my_app_image"
NGROK_SUBDOMAIN="your_subdomain"
```
Stop and remove any existing container
```bash
docker stop $CONTAINER_NAME || true
docker rm $CONTAINER_NAME || true
```
Build the Docker image
```bash
docker build -t $IMAGE_NAME .
```
Run the Docker container
```bash
docker run -d --name $CONTAINER_NAME $IMAGE_NAME
```
Expose the container using ngrok
```bash
ngrok http --subdomain=$NGROK_SUBDOMAIN 80

Get the public URL
```bash
NGROK_URL=$(curl -s http://127.0.0.1:4040/api/tunnels | jq -r '.tunnels[0].public_url')
```
Comment on the GitHub pull request
```curl -X POST -H "Authorization: token $GITHUB_TOKEN" -d '{"body":"Deployment successful! Access your app at '$NGROK_URL'"}' $GITHUB_API_URL
```
Handle errors
```if [ $? -ne 0 ]; then
    curl -X POST -H "Authorization: token $GITHUB_TOKEN" -d '{"body":"Deployment failed."}' $GITHUB_API_URL
    exit 1
fi
```
c. Running the Application
Start the Server:

Run the server script to start listening for webhook events: node server.js.
Test the Setup:

Create a pull request in your repository to trigger the bot and observe the deployment process.


# Deployment Guide

1. Overview of the Deployment Process
The deployment process is triggered by a GitHub bot when a pull request is created or updated. The bot initiates a deploy.sh script that manages the entire deployment workflow. This script:

Stops and removes any existing Docker containers.
Builds and runs a new Docker container with the latest changes.
Uses ngrok to expose the container to the internet.
Comments on the pull request with the deployment status and the URL of the container.
2. deploy.sh Script Breakdown
Here's an in-depth look at the deploy.sh script:

a. Environment Variables
The script starts by sourcing environment variables from a .env file to keep sensitive information secure and configurable.

```bash
#!/bin/bash
set -a
source .env
set +a
```
b. Defining Variables
Variables are defined for the container name, image name, ngrok authentication token, and ngrok subdomain.

```bash
CONTAINER_NAME="my_app_container"
IMAGE_NAME="my_app_image"
NGROK_AUTH_TOKEN="your_ngrok_auth_token"
NGROK_SUBDOMAIN="your_subdomain"
```
c. Stopping and Removing Existing Containers
To avoid conflicts, the script stops and removes any existing Docker container with the same name.

```bash
docker stop $CONTAINER_NAME || true
docker rm $CONTAINER_NAME || true
```
d. Building the Docker Image
Build a new Docker image from the latest code changes.

```bash
docker build -t $IMAGE_NAME .
```
e. Running the Docker Container
Start a new Docker container from the built image.

```bash
docker run -d --name $CONTAINER_NAME $IMAGE_NAME
```
f. Exposing the Container with ngrok
Authenticate ngrok and expose the Docker container using the specified subdomain.

```bash
ngrok authtoken $NGROK_AUTH_TOKEN
ngrok http --subdomain=$NGROK_SUBDOMAIN 80
```
g. Retrieving and Sharing the Public URL
Get the public URL provided by ngrok and prepare it for inclusion in the pull request comment.

```bash
NGROK_URL=$(curl -s http://127.0.0.1:4040/api/tunnels | jq -r '.tunnels[0].public_url')
```
h. Commenting on the Pull Request
Post a comment on the pull request with the status of the deployment and the URL of the deployed container. Handle any errors and provide appropriate feedback.

```bash
curl -X POST -H "Authorization: token $GITHUB_TOKEN" -d '{"body":"Deployment successful! Access your app at '$NGROK_URL'"}' $GITHUB_API_URL

if [ $? -ne 0 ]; then
    curl -X POST -H "Authorization: token $GITHUB_TOKEN" -d '{"body":"Deployment failed."}' $GITHUB_API_URL
    exit 1
fi
```
Monitoring & Logging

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