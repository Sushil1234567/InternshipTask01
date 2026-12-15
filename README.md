# InternshipTask01
This repo is to Automate Code Deployment Using CI/CD Pipeline (GitHub Actions)

**Steps Performed**
- Used a simple NodeJS app
- Created the Dockerfile to containerise the app and mapped to port 3000
- Created a .yml script file under .github/workflows to automate the workflow
- Configured the trigger to run on every push i.e [on: push] to [branch: main]
- Used Dockerhub to push images
- Used GitHub secrets to safegaurd credentials
- Pulled the built image from Dockerhub using GitHub Secrets & GitHub Actions
- Provisioned the incoming traffic under security inbound rules
- Hosted the app on server 3000 (attached screenshots)
