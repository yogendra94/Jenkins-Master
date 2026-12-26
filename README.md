# Flask app with a Jenkins to AWS deployment pipeline

This is a small Flask app I used to build and try out a Jenkins CI/CD pipeline. A GitHub push can trigger Jenkins, which runs linting and unit tests, builds a Docker image, pushes it to Amazon ECR, and deploys a new task definition revision to an ECS service on Fargate. Jenkins sends an email for successful and failed builds.

The app is intentionally simple: `GET /` returns `Hello World`. `POST /check_number` reads an `integer` from JSON and returns `high` when the value is greater than 100, otherwise `low`.

## How the pipeline is connected

```mermaid
flowchart LR
    Dev[Code push] --> GH[GitHub]
    GH -->|push webhook| JC[Jenkins controller]
    JC -->|linux agent| JA[Jenkins agent]
    JA --> Checkout[Checkout]
    Checkout --> Lint[Flake8]
    Lint --> Test[unittest]
    Test --> Build[Docker build]
    Build --> ECR[Amazon ECR]
    ECR --> TD[New ECS task definition revision]
    TD --> Service[Update ECS service]
    Service --> Fargate[AWS Fargate]
    JA --> Email[Success or failure email]
```

## What happens on a push

1. GitHub sends a push event to Jenkins. The Jenkinsfile also declares the `githubPush()` trigger.
2. Jenkins runs the pipeline on an agent labelled `linux` and checks out the repository.
3. It creates a Python virtual environment, installs the requirements and Flake8, then lints `app.py` and `test.py`.
4. It runs the unit tests with `unittest`.
5. It builds a Docker image tagged with the Jenkins build number and also tags it `latest`, then pushes both tags to ECR.
6. It reads the existing ECS task definition, replaces the image for the configured container, and registers a new revision.
7. It updates the configured ECS service to that revision and waits for the service to become stable.
8. Jenkins sends a success or failure email.

The Jenkins version used for this project is `2.580.3`. The Jenkinsfile sets the AWS region to `eu-north-1` and names the ECR repository, ECS cluster, service, task family, and container. These names are configuration for this project and need to exist in your AWS account.

## Run it locally

I ran the app and tests locally with Python `3.14.6`. The Docker image uses Python `3.11-slim`. From the repository directory:

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
python app.py
```

The app listens on port `5000`. Try the home route:

```bash
curl http://localhost:5000/
```

Expected response:

```text
Hello World
```

Try the number endpoint:

```bash
curl -X POST http://localhost:5000/check_number \
  -H 'Content-Type: application/json' \
  -d '{"integer":150}'
```

Expected response:

```json
{"integer":"high"}
```

A value of `100` or less returns `low`. Missing or non-integer values return a JSON error and HTTP 400.

## Run the checks

Run the tests:

```bash
python -m unittest discover -s . -p 'test.py' -v
```

Run Flake8 with the same arguments used in the Jenkinsfile:

```bash
python -m pip install flake8
python -m flake8 app.py test.py --max-line-length=120
```

All five tests passed in my local run. They cover high and low values, missing input, invalid input, and a basic regression loop.

## Build and run the container

Docker is required:

```bash
docker build -t flask-hello-world .
docker run --rm -p 5000:5000 flask-hello-world
```

Then open `http://localhost:5000/`. The image uses Python 3.11 slim and Gunicorn to serve the Flask app.

## What you need for the AWS pipeline

To run the deployment stages, configure these in your own environment:

- A Jenkins controller and an agent with the `linux` label.
- GitHub access and a webhook that can reach Jenkins.
- Python 3, Docker, and the AWS CLI on the Jenkins agent.
- AWS permissions for ECR image push and ECS task definition registration and service update. Use an IAM role or Jenkins-managed credentials; do not put keys in this repository.
- The ECR repository, ECS cluster, ECS service, task family, and container name matching the Jenkinsfile configuration.
- Jenkins support for the `githubPush()` trigger and `emailext` notification step, plus email delivery configuration.

The Jenkinsfile uses `your-email@example.com` as a placeholder recipient. Set your real recipient through a Jenkins-managed value or credential before using email notifications, and keep the address out of the public file. Also check for account IDs, access keys, webhook secrets, and private network details before publishing.

## Screenshots

These are screenshots from my Jenkins and AWS run. I blurred the sender address in the email, the AWS account-specific value in its image URL, and the ECS service ARN.

**Jenkins pipeline:** Build #4 completed successfully through deployment.

![Successful Jenkins pipeline stages](screenshots/jenkins-pipeline.png)

**Jenkins email:** Confirmation for build #4.

![Jenkins success email](screenshots/jenkins-success-email.png)

**Amazon ECR:** The repository contains the `4` and `latest` image tags.

![ECR image tags](screenshots/ecr-image.png)

**Amazon ECS:** The service showed Active, one desired and running task, zero pending tasks, task definition revision 2, and a successful deployment when captured.

![ECS service deployment](screenshots/ecs-service.png)

## AWS cost note

Fargate tasks and EC2 instances can incur charges while running. ECR storage, logs, and network resources may also cost money. Check the resources in your account and stop or remove anything you no longer need.
