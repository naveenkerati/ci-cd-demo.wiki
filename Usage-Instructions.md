# CI-CD Demo with AWS CodePipeline

This page will go through the steps to follow to implement continuous Deployment of docker images to AWS ECS.

### **Architecture Diagram:**
![architecture](https://github.com/naveenkerati/ci-cd-demo/blob/master/images/architec.png)

For creating Demo I have chosen a simple node.js web application. You can choose CodePipeline for continuous delivery of Android, Java or any other application. AWS CodePipeline is platform and language agnostic. 

**Running this Demo**
1. Setup the GitHub Repo

For this, you can create a fork of Repository [CI-CD Demo](https://github.com/naveenkerati/ci-cd-demo). If you do not know how to fork a Repo, please find the article [Fork A Repo](https://help.github.com/articles/fork-a-repo/) as useful.

2. Setup AWS CodePipeline. 

We actually set up three stages in AWS CodePipeline i.e Source, Build and Staging(Deployment)

**Source Stage:**

For Source Stage, select GitHub and choose the repository you want to keep track of. 

**Build Stage**

For Build Stage, we are going to use AWS CodeBuild to build the docker image and push the image to AWS ECR.
buildspec.yml need to be defined in the root folder of the source repository. Before creating this stage you need to set up AWS ECR, AWS ECS Cluster, Service and Task Definition 



    version: 0.2
    env:
     variables:
       REPO:"ECR URI"
    phases:
      pre_build:
       commands:
        - printenv
        - echo $CODEBUILD_RESOLVED_SOURCE_VERSION
        - TAG=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | head -c 8)
        - echo Logging in to Amazon ECR...
        - $(aws ecr get-login --no-include-email --region us-east-1)
      build:
       commands:
        - echo $TAG
        - echo $REPO
        - docker build --tag $REPO:$TAG .
      post_build:
       commands:
        - docker push $REPO:$TAG
        - printf '[{"name":"express","imageUri":"%s"}]' $REPO:$TAG > imagedefinitions.json
    artifacts:
     files: imagedefinitions.json

> You need to change the **name** in buildspec.yml to the container name you defined in the service's task definition in **AWS ECS** 

> You also need to define REPO Variable in buildspec.yml to your ECR URI.

**For Deployment stage:**

Select ECS as the Deployment option and enter the cluster name and service name that needs to be updated. 
