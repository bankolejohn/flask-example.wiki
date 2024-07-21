
![26350515](https://github.com/user-attachments/assets/2fd99e17-ea74-4528-9815-525b9057b8b6)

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

**Probot**: A Node.js framework that simplifies building GitHub Apps. It provides a robust set of tools to handle GitHub webhooks and API interactions.

**Octokit**: GitHub's official SDK, available in multiple languages (JavaScript, Ruby, Python). It provides a straightforward way to interact with the GitHub API, suitable for building custom bots.

**Hubot**: A framework for creating bots, originally created by GitHub. While not exclusive to GitHub, it can be integrated to automate tasks within GitHub repositories.

**GitHub CLI**: You can script bot actions using GitHub's command-line interface, though it's less common for comprehensive bot development compared to other frameworks.

Each of these frameworks facilitates building and managing GitHub Apps, allowing you to automate and enhance your GitHub workflows effectively.
Our GitHub Bot was created using javascript with other dependencies. 
To learn more about creating GitHub bot, follow these links [Building a Github App](https://docs.github.com/en/apps/creating-github-apps/writing-code-for-a-github-app/building-a-github-app-that-responds-to-webhook-events) and [Making a GitHub Bot](https://www.geeksforgeeks.org/making-a-github-bot/)


#### Objectives:

**Automate Deployment**: Automatically deploy the app in an isolated Docker container upon each pull request.

**Real-Time Feedback**: Provide real-time feedback by commenting on the status of the deployment.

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

**Status Reporting**: The bot comments on the pull request with the success or failure status of the deployment.

**URL Exposure**: The bot uses ngrok to expose the container's URL and shares it in the pull request comments.


# Prerequisites 

1. **deploy.sh Script**
2. **Ngrok**
3. **GitHub Webhook**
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

For this project, we will be using a simple python app

![p-app](https://github.com/user-attachments/assets/1b2e8e95-707a-4331-8edd-d54184d61210)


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

![p-app-2](https://github.com/user-attachments/assets/90faec76-8229-4f65-a012-2e8d3c3a80a5)


Build your docker image 
```bash
docker build -t <image name> .
```

Run your container 
```bash
docker run -p 5000 -d <image name>
```

To run the app locally as a container, ensure you have your docker daemon running. You can use a tool like Docker Desktop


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

## 1. Overview of the Deployment Process
The deployment process is triggered by a GitHub bot when a pull request is created or updated. The bot initiates a deploy.sh script that manages the entire deployment workflow. This script:

Stops and removes any existing Docker containers.
Builds and runs a new Docker container with the latest changes.
Uses ngrok to expose the container to the internet.
Comments on the pull request with the deployment status and the URL of the container.

## 2. deploy.sh Script Breakdown

![p-app-3](https://github.com/user-attachments/assets/a16f7999-8583-479b-b2a8-715858b081ed)

Here's an in-depth look at the deploy.sh script:

a. **Environment Variables**
The script starts by sourcing environment variables from a .env file to keep sensitive information secure and configurable.

```bash
#!/bin/bash
set -a
source .env
set +a
```
b. **Defining Variables**
Variables are defined for the container name, image name, ngrok authentication token, and ngrok subdomain.

```bash
CONTAINER_NAME="my_app_container"
IMAGE_NAME="my_app_image"
NGROK_AUTH_TOKEN="your_ngrok_auth_token"
NGROK_SUBDOMAIN="your_subdomain"
```
c. **Stopping and Removing Existing Containers**
To avoid conflicts, the script stops and removes any existing Docker container with the same name.

```bash
docker stop $CONTAINER_NAME || true
docker rm $CONTAINER_NAME || true
```
d. **Building the Docker Image**
Build a new Docker image from the latest code changes.

```bash
docker build -t $IMAGE_NAME .
```
e. **Running the Docker Container**
Start a new Docker container from the built image.

```bash
docker run -d --name $CONTAINER_NAME $IMAGE_NAME
```
f. **Exposing the Container with ngrok**
Authenticate ngrok and expose the Docker container using the specified subdomain.

```bash
ngrok authtoken $NGROK_AUTH_TOKEN
ngrok http --subdomain=$NGROK_SUBDOMAIN 80
```
g. **Retrieving and Sharing the Public URL**
Get the public URL provided by ngrok and prepare it for inclusion in the pull request comment.

```bash
NGROK_URL=$(curl -s http://127.0.0.1:4040/api/tunnels | jq -r '.tunnels[0].public_url')
```
h. **Commenting on the Pull Request**
Post a comment on the pull request with the status of the deployment and the URL of the deployed container. Handle any errors and provide appropriate feedback.

```bash
curl -X POST -H "Authorization: token $GITHUB_TOKEN" -d '{"body":"Deployment successful! Access your app at '$NGROK_URL'"}' $GITHUB_API_URL

if [ $? -ne 0 ]; then
    curl -X POST -H "Authorization: token $GITHUB_TOKEN" -d '{"body":"Deployment failed."}' $GITHUB_API_URL
    exit 1
fi
```
# Monitoring & Logging

1. Bot Server Monitoring and Logging

a. Monitoring

Health Checks:

Implement a /health endpoint to verify server status.
Example: app.get('/health', (req, res) => res.send('Bot server is healthy'));
Resource Usage:

Use tools like top, htop, or cloud monitoring solutions to track CPU, memory, and disk usage.
Uptime Monitoring:

Employ external services like Pingdom or UptimeRobot to monitor the bot server's availability and alert you if it goes down.

b. Logging

Console Logging:

Log key events and errors using console.log and console.error.
javascript
```bash
app.post('/webhook', (req, res) => {
  console.log(`Received event: ${JSON.stringify(req.body)}`);
  // Execution logic...
  if (error) console.error(`Error: ${error.message}`);
});
```
Persistent Logging:

Redirect logs to a file for historical tracking.
```bash
node server.js >> server.log 2>&1
```
Centralized Logging:

Use services like ELK Stack or cloud-based solutions (AWS CloudWatch, Google Cloud Logging) for centralized log management.

2. deploy.sh Script Monitoring and Logging

a. Monitoring

Script Status:

Ensure the script completes successfully and handles errors with meaningful exit codes.
Scheduled Checks:

Optionally, set up cron jobs to verify deployment status periodically.

b. Logging

Capture Output:

Log the output and errors of the deployment script to track execution details.
```bash
LOGFILE="deploy.log"
exec > >(tee -a ${LOGFILE}) 2>&1

echo "Starting deployment..."
# Deployment commands...
```
Error Handling:

Log and report errors if they occur during the deployment.
```bash
if [ $? -ne 0 ]; then
    curl -X POST -H "Authorization: token $GITHUB_TOKEN" -d '{"body":"Deployment failed."}' $GITHUB_API_URL
    exit 1
fi
```
c. ngrok Monitoring

Status Checks:

Monitor ngrok status through its web dashboard (http://127.0.0.1:4040).
Logs:

Access ngrok logs via the web interface or command line to track tunnel activity.

3. Review and Analysis

Regular Review:

Periodically review logs and monitoring data to identify trends and recurring issues.
Alerts and Notifications:

Set up alerts for critical issues like deployment failures or server downtimes through email, Slack, or SMS.

Performance Metrics:

Track metrics such as deployment times and error rates to optimize the process and server performance.

# Security

Securing your deployment process, bot server, and associated components is crucial to protect against unauthorized access, data breaches, and other potential threats. Here's a detailed overview of security measures you should implement:

1. **Securing the Bot Server**

a. Authentication and Authorization

Access Controls:

Ensure that only authorized personnel can access the bot server. Use strong authentication methods like SSH keys and ensure proper permissions.
Bot Access Tokens:

Store and handle bot tokens securely. Avoid hardcoding tokens in your source code. Use environment variables or secure vault services to manage sensitive tokens.
API Token Management:

Use GitHub's personal access tokens with minimal permissions necessary for the bot. Regularly rotate tokens to mitigate the risk of compromise.

b. Network Security

Firewall Rules:

Implement firewall rules to restrict access to your bot server. Only allow necessary ports and IP addresses.
Encryption:

Use HTTPS to encrypt data in transit between the bot server and GitHub. Ensure all communications are secure.
Secure ngrok Configuration:

Use ngrok's authentication features to restrict access to your public tunnels if sensitive data is involved. Monitor and rotate ngrok authtokens periodically.

c. Server Hardening

Update Software Regularly:

Keep your server's operating system and software up to date with the latest security patches.
Minimize Installed Packages:

Install only necessary software and services to reduce the attack surface.
Intrusion Detection:

Implement intrusion detection systems (IDS) to monitor for unusual activities or potential breaches.

2. **Securing the deploy.sh Script**

a. Sensitive Data Handling

Environment Variables:

Store sensitive information such as API keys, tokens, and passwords in environment variables rather than hardcoding them in the script.
Secrets Management:

Use secrets management tools (e.g., AWS Secrets Manager, HashiCorp Vault) to securely store and retrieve sensitive data.

b. Script Security

Permission Management:

Ensure that only authorized users can execute the deploy.sh script. Set appropriate file permissions (e.g., chmod 700 deploy.sh).
Input Validation:

Validate and sanitize any inputs to the script to prevent injection attacks or unauthorized commands.
Error Handling:

Implement error handling and logging within the script to avoid disclosing sensitive information in error messages.


3. **Securing GitHub Integrations**

a. GitHub Webhook Security

Secret Tokens:

Use secret tokens in webhooks to validate requests. Verify that incoming webhook payloads are genuinely from GitHub.
IP Whitelisting:

Restrict incoming requests to known IP addresses of GitHub's servers if possible.

b. Repository Security
Access Controls:

Use repository access controls to manage who can view or modify the repository. Regularly review and update access permissions.
Branch Protection:

Implement branch protection rules to prevent unauthorized changes and ensure that all pull requests are reviewed before merging.
Audit Logs:

Monitor and review audit logs in GitHub to track changes and access to the repository.

4. **General Best Practices**

a. Regular Security Audits

Conduct regular security audits and vulnerability assessments to identify and address potential weaknesses.

b. Incident Response Plan
Develop and maintain an incident response plan to quickly address and recover from security breaches or incidents.

c. Training and Awareness
Ensure that all team members are aware of security best practices and are trained to recognize and handle potential security threats.

# Testing

Effective testing is essential to ensure that your deployment process works as expected and that your application is reliable and secure. Here’s a detailed approach to testing your GitHub bot deployment process, including unit tests, integration tests, and end-to-end tests.

**1. Unit Testing**

a. Testing the Bot Server

Functionality Tests:

Test individual functions of your bot server script to ensure they work correctly.
For Node.js, use a testing framework like Mocha or Jest.
Example: Testing the webhook handling function.
javascript
Copy code
const assert = require('assert');
const { handleWebhook } = require('./webhookHandler');

describe('Webhook Handling', () => {
  it('should process pull request events correctly', () => {
    const req = { body: { action: 'opened' } };
    const res = { sendStatus: (status) => assert.equal(status, 200) };
    handleWebhook(req, res);
    // Additional assertions
  });
});
Mocking External Services:

Use mocking libraries to simulate interactions with external services like GitHub or Docker to isolate and test the bot server's behavior.

b. Testing the deploy.sh Script

Unit Tests:

Test individual commands or functions within the deploy.sh script to ensure they perform correctly.
Example: Test Docker commands separately using mock Docker environments or containers.

Error Handling Tests:

Simulate error conditions (e.g., failed Docker commands) to verify that the script handles them gracefully and logs the appropriate error messages.

**2. Integration Testing**

a. Testing the Bot Server and Deployment Workflow

Integration Tests:

Test the interaction between the bot server, deployment script, and GitHub API.
Use a testing environment where you can simulate pull requests and verify the bot's response and deployment execution.
Example: Use a test GitHub repository and a test bot server to ensure the entire workflow from pull request creation to deployment is functional.

Mock Services:

Employ tools like ngrok in a controlled environment to test how the bot handles and exposes the container. Use mock ngrok instances to simulate different scenarios.

b. Testing with Real GitHub Events

Simulated Events:

Create pull requests in a test repository to trigger the bot and observe its behavior.
Validate that the bot correctly initiates the deployment script and provides accurate status updates.
End-to-End Workflow:

Test the full deployment workflow from pull request creation to application exposure via ngrok. Verify that the bot executes the script, deploys the container, and exposes the URL as expected.

3. End-to-End Testing

a. Testing the Complete System

End-to-End Scenarios:

Create comprehensive test scenarios that cover the entire deployment process, including bot interactions, script execution, and application exposure.
Example: Create a pull request, ensure the bot starts the deployment, and verify that the application is correctly deployed and accessible via the ngrok URL.

Testing Environments:

Set up dedicated staging or testing environments that mirror production to perform end-to-end tests. This helps ensure that testing does not interfere with live systems.

b. Automated Testing

CI/CD Integration:

Integrate automated testing into your continuous integration/continuous deployment (CI/CD) pipeline if applicable.
Although GitHub Actions are not used in this project, consider using other CI/CD tools to run tests automatically upon code changes.
Automated Scripts:

Develop automated test scripts that simulate user interactions, check deployment status, and validate application functionality.

**4. Performance and Load Testing**

Performance Testing:

Test the performance of your bot server and deployment script under different loads to ensure they handle high volumes of requests effectively.
Load Testing:

Simulate high loads or concurrent requests to test the bot server's and deployment script's robustness and scalability.

**5. Security Testing**

Vulnerability Scanning:

Use security scanning tools to identify vulnerabilities in your bot server, deployment script, and application.
Penetration Testing:

Conduct penetration tests to identify and address potential security weaknesses in the entire deployment process.

**6. User Acceptance Testing (UAT)**

Stakeholder Feedback:

Involve stakeholders in testing to ensure the deployment process meets their requirements and expectations.
Real-World Scenarios:

Test the deployment process using real-world scenarios and user interactions to validate its effectiveness and reliability.

# Troubleshooting

Effective troubleshooting is crucial for identifying and resolving issues quickly in your deployment process. Here’s a detailed guide to troubleshooting common issues:

**1. Bot Server Issues**

a. Bot Not Responding to Webhooks

Check Webhook Configuration:

Verify that the webhook URL in GitHub is correctly set to your bot server’s endpoint.
Ensure the webhook secret in GitHub matches the one used by your bot.

Server Logs:

Review the bot server logs for errors or issues related to webhook processing.
Example: tail -f /var/log/bot-server.log

Network Issues:

Ensure the bot server is accessible from GitHub. Check firewall rules and network configurations.

Webhook Payloads:

Test webhook payloads using tools like Postman to ensure your bot server handles them correctly.
b. Authentication Errors
Check API Tokens:

Ensure that the bot’s API tokens are valid and have the necessary permissions.
Verify that tokens are stored securely and not exposed in source code.

Token Expiration:

Check if tokens have expired or need to be refreshed. Update them in the bot’s environment configuration.

Credentials Management:

Ensure that credentials are correctly set in environment variables or secret management tools.

**2. Deployment Script Issues**

a. Script Failing to Execute

Check Syntax Errors:

Review the deploy.sh script for syntax errors or incorrect commands. Use bash -n deploy.sh for syntax checking.

Execution Permissions:

Ensure the script has the correct permissions to execute. Use chmod +x deploy.sh to make it executable.

Logs and Outputs:

Review the deployment script’s logs and output files for error messages.
Example: tail -f deploy.log

Environment Variables:

Verify that all necessary environment variables are set and accessible by the script.

b. Docker Issues

Container Failures:

Check container logs using docker logs <container_id> to diagnose why a container might not be running.
Image Build Errors:

Review Dockerfile and build logs for errors. Ensure that all dependencies are correctly specified.
Network Configuration:

Ensure Docker networks and ports are properly configured and not conflicting with other services.

3. Ngrok Issues

a. Ngrok Tunnel Not Working

Ngrok Status:

Verify the ngrok tunnel status using the web dashboard (http://127.0.0.1:4040) or command line.
Check for errors or connection issues.
Configuration:

Ensure ngrok is correctly configured with the appropriate ports and authentication settings.
Network Issues:

Check if network restrictions or firewalls are blocking ngrok connections.

4. General Troubleshooting Steps

Reproduce the Issue:

Attempt to reproduce the issue in a controlled environment to understand the problem better.
Consult Documentation:

Refer to relevant documentation for the bot server, deployment script, and tools used for guidance on known issues and solutions.

Seek Help:

Contact team members or support channels if the issue persists. Provide detailed information about the problem and steps already taken.

Monitor Logs:

Continuously monitor system and application logs to identify and resolve issues proactively.

Test Changes:

Test any changes or fixes in a staging environment before applying them to production.

# Contact Information

1. Team Members

LadyOps - Project Lead
Email: john.doe@example.com
Majestic - Lead Developer
Email: jane.smith@example.com
John - Operations Manager
Email: bankolejohn@gmail.com
Bob Lee - QA Engineer
Email: bob.lee@example.com

2. Support

Support Team
Email: hng-team-3@slack.com
Ticket System: hng-project-3
Issue Reporting: Use the ticket system with detailed descriptions.

3. Escalation

Support Team Lead: support.lead@example.com
Escalation Contact: Alice Johnson - alice.johnson@example.com

4. Resources

Help Documentation: [make bot](https://www.geeksforgeeks.org/making-a-github-bot/), [ngrok](ngrok.com), [make bot](https://docs.github.com/en/apps/creating-github-apps/writing-code-for-a-github-app/building-a-github-app-that-responds-to-webhook-events)

For feedback, use ladyops.com/feedback or email majestic@example.com.

