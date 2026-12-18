# GitLab CI/CD Deployment

## Part 1: Theory

This part introduces the fundamental concepts of deployment in GitLab CI/CD.

The theory covers:

- **Deployment Environments:** Understanding staging and production environments.
- **Job Variables:** Understanding the use of variables in GitLab CI/CD jobs.
- **Defining Local Variables:** Learning how to define and use variables in a CI/CD configuration.
- **Manual Deployment:** Understanding manual deployment and its use cases.
- **Merge Requests:** Understanding their role in collaborative development and deployment workflows.

## Part 2: Practical Lab

The practical lab focuses on deploying a containerized application to **staging and production environments using AWS EC2 and GitLab CI/CD**.

The lab covers:

- Creating two Ubuntu EC2 instances in the AWS `us-east-1a` availability zone.
- Installing Docker on both instances.
- Configuring four GitLab CI/CD environment variables: `SSH_KEY`, `SSH_USER`, `HOSTNAME_DEPLOY_STAGING`, and `HOSTNAME_DEPLOY_PROD`.
- Adding two deployment jobs to the GitLab CI/CD pipeline, one for staging and one for production.
- Configuring deployment to run only on the `master` branch.

### Practical Lab Documentation

The complete practical lab documentation is available in this repository in both formats:

- **Word:** `GitLab CI_Practical Lab_Deployment.docx`
- **PDF:** `GitLab CI_Practical Lab_Deployment.pdf`

## Learning Outcomes

By completing this module, learners will understand the core deployment concepts and how to configure a GitLab CI/CD pipeline to deploy a Dockerized application to staging and production environments on AWS EC2.

## Author

**Tsebaze**  
