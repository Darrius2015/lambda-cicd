# AWS CI/CD Automation with GitHub Actions, Lambda & CloudFormation

### Project Overview

This project demonstrates how GitHub Actions can automate AWS Lambda application deployments and AWS CloudFormation infrastructure validation.

As part of my Cloud Engineering Academy training, I configured two GitHub Actions workflows to automate code deployment, validate infrastructure changes through pull requests and manage temporary AWS test resources.

The project also involved troubleshooting workflow failures and implementing automated infrastructure cleanup.

Technologies Used

* GitHub Actions: CI/CD workflow automation.
* AWS Lambda: Serverless application deployment.
* AWS CloudFormation: Infrastructure as Code (IaC).
* Amazon S3: Temporary infrastructure testing.
* AWS CLI: Interacting with AWS services through commands.
* Python 3.12: Application language and workflow environment.
* YAML: Defining GitHub Actions workflows and CloudFormation templates.
* Git & GitHub: Version control, branching, commits and pull requests.

### 1. The Problem

Manually deploying application code and validating infrastructure changes can be time-consuming, repetitive and prone to human error.

Developers may need to package application files, upload them to AWS and check infrastructure configurations whenever changes are made.

Repeating these tasks manually increases the risk of mistakes and inconsistent deployments.

The aim of this project was to use CI/CD automation to make these processes more efficient, consistent and reliable while reducing manual deployment effort.

### 2. What I Built

I configured two GitHub Actions workflows.

Workflow 1 — AWS Lambda Deployment

This workflow automatically updates an existing AWS Lambda function whenever changes are pushed to the main branch.

Deployment process:

1. A developer pushes changes to the main branch.
2. GitHub Actions starts the deployment workflow.
3. The workflow checks out the repository.
4. Python 3.12 is configured and dependencies are installed on the runner.
5. AWS credentials are configured using GitHub Secrets.
6. The Lambda application directory is packaged into a ZIP file.
7. The AWS CLI updates the existing Lambda function.

Workflow file: .github/workflows/lambda.yml

Deployment command:

```
aws lambda update-function-code \
  --function-name my-test-cidi-lambda \
  --zip-file fileb://function.zip
```
This removes the need to manually upload the Lambda application code for each deployment.

### Workflow 2 — CloudFormation Pull Request Validation

The second workflow automates CloudFormation template validation and temporary infrastructure deployment.

When a pull request is opened or updated and matches the configured file paths, GitHub Actions:

1. Checks out the repository.
2. Configures AWS credentials.
3. Validates the CloudFormation template.
4. Submits a request to create a temporary CloudFormation stack containing an S3 bucket.
5. Posts a comment on the pull request identifying the test stack.

Each temporary stack uses the pull request number in its name.

For example:
```
pr-test-stack-3
```


This helps associate temporary infrastructure with a specific pull request.

Workflow file: .github/workflows/cfn-validate-pr.yml

Automated Infrastructure Cleanup

I also configured a cleanup job that runs when a qualifying pull request is merged.

The job identifies the temporary CloudFormation stack associated with that pull request and submits a deletion request through the AWS CLI.
```
aws cloudformation delete-stack \
  --stack-name "$stack_name"
```

This helps prevent temporary test infrastructure from being left in AWS unnecessarily.

### 3. Technical Decisions

Why I Used GitHub Actions

I used GitHub Actions to automate deployment processes rather than repeatedly packaging and uploading application code manually.

By configuring a workflow that runs when changes are pushed to the main branch, I reduced the need for repetitive manual deployment steps.

This approach improves efficiency, makes deployments more consistent and reduces opportunities for human error.

Why I Used Temporary CloudFormation Stacks

I used temporary CloudFormation stacks to test infrastructure changes before merging them into the main branch.

Testing changes in a separate environment helps identify configuration errors and deployment problems without directly modifying existing production infrastructure.

This reduces the risk of introducing faulty infrastructure changes and provides an opportunity to troubleshoot issues before merging.

Automated cleanup also helps reduce unnecessary resource usage.

### 4. Troubleshooting — What Broke and How I Fixed It

Issue 1 — S3 Bucket Naming Conflict

During CloudFormation deployment testing, I encountered an S3 bucket naming conflict.

Amazon S3 bucket names must be unique within their naming scope, so attempting to create a bucket with an unavailable name can cause stack creation to fail.

Resolution:

I updated the CloudFormation template to incorporate the AWS account ID and environment into the bucket name, reducing the likelihood of naming conflicts.

After making the change, I tested the updated template through the pull request validation workflow.

Issue 2 — Automated Cleanup Job Not Running

Another problem occurred when the cleanup job failed to execute after merging a pull request.

This meant temporary CloudFormation test infrastructure was left in AWS.

Resolution:

I investigated the GitHub Actions workflow configuration and identified that the pull request event triggers and job conditions needed updating.

I added the closed event:
```
on:
  pull_request:
    types: [opened, synchronize, reopened, closed]
```
I also configured the cleanup job to run only when a pull request had been merged:

if: github.event.pull_request.merged == true

The validation job was configured to skip closed pull requests.

After committing and pushing the changes, I opened another pull request to test the updated workflow.

When I merged Pull Request #3, the cleanup-on-merge job executed successfully.

I then checked AWS CloudFormation and confirmed that the temporary test stack had been removed.

This helped me better understand GitHub Actions event triggers, conditional job execution and CI/CD troubleshooting.

### 5. Results and Lessons Learned

Through this project, I successfully configured GitHub Actions workflows for AWS Lambda deployment and CloudFormation infrastructure validation.

The project demonstrated how automation can reduce repetitive deployment tasks and improve consistency.

I also successfully tested automated cleanup of temporary CloudFormation infrastructure after resolving the workflow configuration issue.

My key takeaways were:

* Understanding how GitHub Actions workflows respond to repository events.
* Learning how Git, GitHub and AWS services work together in a CI/CD pipeline.
* Using CloudFormation to define and provision infrastructure.
* Recognising the importance of testing infrastructure changes before merging.
* Developing practical troubleshooting skills when automated workflows fail.

One of the most important lessons was understanding why automation is used rather than simply following instructions to configure it.

Repository Structure
```
lambda-cicd/
├── .github/
│   └── workflows/
│       ├── lambda.yml
│       └── cfn-validate-pr.yml
├── cloudformation/
│   └── s3-bucket.yml
├── lambda/
│   ├── lambda_function.py
│   └── requirements.txt
└── README.md
```

Future Improvements

Potential improvements include:

* Waiting for CloudFormation stack creation to complete before reporting successful deployment.
* Improving cleanup reliability for pull requests that do not match the current path filters.
* Adding automated tests for the Python Lambda application.
* Improving dependency packaging for Lambda functions that require third-party libraries.
* Exploring short-lived AWS authentication using GitHub Actions OpenID Connect (OIDC).

Project Context

This project was completed as part of my Cloud Engineering Academy training to develop practical experience with AWS, GitHub Actions, Infrastructure as Code and CI/CD automation.
