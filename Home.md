# CI-CD Demo

This page will go through the steps to follow to implement continuous Deployment of docker images to AWS ECS.

### **Architecture Diagram:**
![architecture](https://github.com/naveenkerati/ci-cd-demo/blob/master/images/architec.png)

For creating Demo I have chosen a simple node.js web application. You can choose Codepipeline for continuous delivery of Android, Java or any other application. AWS CodePipeline is platform and language agnostic. 

**Running this Demo**
1. Setup the GitHub Repo

For this, you can create a fork of Repository [CI-CD Demo](https://github.com/naveenkerati/ci-cd-demo). If you do not know how to fork a Repo, please find the article [Fork A Repo](https://help.github.com/articles/fork-a-repo/) as useful.

2. Setup AWS CodePipeline. 

In this setup we need 
