# Jenkins task
## MCQs Questions
1 . **What is Jenkins mainly used for?**

A) Server Monitoring

B) Continuous Integration and Continuous Delivery

C) Database Management

D) Container Orchestration

**Answer** : B) Continuous Integration and Continuous Delivery

2 . **Which type of job allows you to define build steps using code
in Jenkins?**

A) Freestyle Project

B) Pipeline Project

C) Multi-Configuration Project

D) External Job

**Answer** : B) Pipeline Project

3 . **Which file is used to define a pipeline in Jenkins?**

A) pipeline.yaml

B) dockerfile

C) Jenkinsfile

D) build.gradle

**Answer** : C) Jenkinsfile

4 . **What is the purpose of a Jenkins Agent (Node)?**

A) To store source code

B) To execute jobs assigned by the Jenkins controller

C) To manage plugins

D) To configure webhooks

**Answer** : B) To execute jobs assigned by the Jenkins controller

5️ . **Which plugin is required to connect Jenkins with GitHub?**

A) Docker Plugin

B) Git Plugin

C) Kubernetes Plugin

D) Maven Plugin

**Answer** : B) Git Plugin

6️ . **What is the purpose of a Webhook in Jenkins CI/CD?**

A) To install plugins

B) To trigger build automatically on code push

C) To secure Jenkins server

D) To restart Jenkins

**Answer** : B) To trigger build automatically on code push

7 . **Which command is used inside Jenkins Pipeline to execute shell commands?**

A) bash

B) cmd

C) sh

D) run

**Answer** : C) sh

8️ . **What is the purpose of post block in Jenkins Pipeline?**

A) Define environment variables

B) Execute steps after pipeline stages

C) Define agents

D) Install plugins

**Answer** : B) Execute steps after pipeline stages

9️ . **What is the use of sshagent in Jenkins Pipeline?**

A) Install SSH on server

B) Store SSH keys

C) Use stored SSH credentials during execution

D) Restart SSH service

**Answer** : C) Use stored SSH credentials during execution

10 . **What happens if a stage fails in Jenkins Pipeline (by default)?**

A) The pipeline continues to next stage

B) The pipeline stops execution

C) Jenkins restarts automatically

D) All stages are skipped but marked successful

**Answer** : B) The pipeline stops execution
## Scenario Based questions
You are hired as a **Junior DevOps Engineer** in a startup fitness company called 
**FitLife Gym** .

The development team has created a static HTML website for the gym.

Your manager has assigned you the following tasks:

1. Set up CI/CD infrastructure.
2. Host the website on a target server.
3. Ensure automatic deployment when code is pushed to GitHub.
4. Troubleshoot and fix pipeline issues if deployment fails.
5. You are responsible for complete automation.
### Task 1: Infrastructure Setup
Create two Linux servers:

![alt text](instance.png)
1. **Jenkins Server**
- Install Java

![alt text](update.png)
- Install Jenkins

![alt text](<jenkins ins.png>)
![alt text](<status jenk.png>)
- Configure required plugins

![alt text](<github plugin.png>)
![alt text](<ssh agent plugin.png>)
![alt text](<pipeline plugin.png>)
![alt text](<plugin git.png>)
- Configure SSH credentials

![alt text](cred.png)
![alt text](gym-key.png)
2. **Target Server**
- Install nginx

![alt text](nginx.png)
![alt text](<nginx 2.png>)

- Ensure port 80 is open

![alt text](<port 80.png>)
- Website should be accessible via browser

![alt text](browser.png)
### Task 2: Create GitHub Repository
1. Create a new public GitHub repository:
```
gym-static-website
```
![alt text](github.png)
2. Add the following HTML code:
## Simple Gym HTML Website Code
```
<!DOCTYPE html>
<html>
<head>
    <title>FitLife Gym</title>
    <style>
        body {
            font-family: Arial;
            text-align: center;
            background-color: #111;
            color: white;
        }
        .container {
            margin-top: 100px;
        }
        h1 {
            color: #00ff99;
        }
        button {
            padding: 10px 20px;
            background-color: #00ff99;
            border: none;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Hello from FitLife Gym</h1>
        <p>Transform Your Body. Transform Your Life.</p>
        <button>Join Now</button>
    </div>
</body>
</html>
```
![alt text](index.html.png)
Push this code to GitHub .

![alt text](repo.png)
### Task 3: Make Required Change
Modify the website:

Change:
```
Hello from FitLife Gym
```
To:
```
Hi from FitLife Gym
```
![alt text](modify.png)
Push the changes to GitHub.

### Task 4: Configure Webhook
- Configure GitHub webhook
- Trigger Jenkins job automatically on push

![alt text](webhook.png)
### Task 5: Jenkins Pipeline 
Create a Pipeline Job and add the following Jenkinsfile:

Students must troubleshoot and fix it.

![alt text](jenkinsfile.png)
### Jenkinsfile
```
pipeline {
    agent any
    environment {
        SERVER_IP      = '172.31.1.200'
        SSH_CREDENTIAL = 'gym-key'
        REPO_URL       = 'https://github.com/your-username/gyyour-username/gy
        m-static-website.git'
        BRANCH         = 'main'
        REMOTE_USER    = 'ubuntu'
        REMOTE_PATH    = '/var/www/html'
    }
    stages {
        stage('Clone Repository') {
            steps {
                git branch: "${BRANCH}", url: "${REPO_URL}"
            }
        }
        stage('Deploy to Target Server') {
            steps {
                sshagent(['wrong-credential-id']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no ${REMOTE_USER}@${SERVER_IP} 'mkdir -p ${REMOTE_PATH}'
                        scp -o StrictHostKeyChecking=no -r * ${REMOTE_USER}@${SERVER_IP}:${REMOTE_PATH}
                    """
                }
            }
        }
        stage('Restart Nginx') {
            steps {
                sshagent([SSH_CREDENTIAL]) {
                    sh """
                        ssh -o StrictHostKeyChecking=no ${REMOTE_USER}@${SERVER_IP} 'sudo systemctl restart nginxx'
                    """
                }
            }
        }
    }
    post {
        success {
            echo 'Deployment Successful'
        }
        failure {
            echo 'Deployment Failed'
        }
    }
}
```
![alt text](item.png)
![alt text](jen-item.png)
![alt text](<item 3.png>)

### Outcome 
- Before Modifying with webhook Trigger

![alt text](app-outcome.png)
- After Modifying 

![alt text](change.png)