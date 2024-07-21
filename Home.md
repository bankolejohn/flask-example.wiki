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

You can also run the app as a container

Write the dockerfile

Build your docker image 
```bash
docker build -t <image name> .
```

Run your container 
```bash
docker run -p 5000 -d <image name>
```

This runs the app locally, ensure you have your docker daemon running. You can use a tool like Docker Desktop.

Our goal here is to make GitHub bot run this app as a container on every pull request made to this repo. NOt only that, the Bot also passes a comment on the status of the deloyment and exposes the url of the container. We will be using a number of tools like Ngrok, Bash Script, Javascripts to achieve this.

GitHub Bots: What and Why


What are GitHub bots?
Applications that runs automation on GitHub, using GitHub WebHooks and APIs.

What can bots do?
Many things: it can automatically respond to users, apply labels, close issues, create new issues, and even merge pull requests. Use the extensive GitHub APIs and automate your workflow!

Why use bots?
By automating your workflow, you can focus on real collaboration, instead of getting stuck doing boring housekeeping things.


In this project, we will be using GitHUb Bot to initiate a bash script - deploy.sh
The bash script contains all our deployment process. Upon pull request, the Bot triggers or activates the script. 
LEt's have a look at our deploy.sh script

*Purpose*: Automates the process of building and running a Docker container, exposing it with ngrok, and providing a public URL.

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
