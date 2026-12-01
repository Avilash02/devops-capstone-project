# DevOps Capstone Project – Customer Accounts Service

![Build Status](https://github.com/Avilash02/devops-capstone-project/actions/workflows/ci-build.yaml/badge.svg)

A RESTful Customer Accounts microservice developed as part of the IBM DevOps and Software Engineering Capstone Project.

## Project Overview

This project demonstrates the development and delivery of a Flask-based REST API using DevOps practices, automated testing, continuous integration, containerization, and deployment automation.

The application allows users to create, retrieve, update, list, and delete customer account records.

## Technologies Used

- Python
- Flask
- Flask-SQLAlchemy
- PostgreSQL
- REST API
- Git and GitHub
- GitHub Actions
- Docker
- Kubernetes
- Tekton

## REST API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/accounts` | Create an account |
| GET | `/accounts` | List all accounts |
| GET | `/accounts/{id}` | Read an account |
| PUT | `/accounts/{id}` | Update an account |
| DELETE | `/accounts/{id}` | Delete an account |
| GET | `/health` | Check application health |

## Project Structure

```text
devops-capstone-project/
├── service/
│   ├── common/
│   ├── config.py
│   ├── models.py
│   └── routes.py
├── tests/
│   ├── test_cli_commands.py
│   ├── test_models.py
│   └── test_routes.py
├── deploy/
├── tekton/
├── requirements.txt
├── setup.cfg
├── Makefile
└── README.md
```

## Local Development

### 1. Clone the repository

```bash
git clone https://github.com/Avilash02/devops-capstone-project.git
cd devops-capstone-project
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure the database

Configure the PostgreSQL connection using environment variables:

- DATABASE_USER
- DATABASE_PASSWORD
- DATABASE_NAME
- DATABASE_HOST

### 4. Run the application

```bash
flask run
```

### 5. Run unit tests

```bash
python -m unittest discover -s tests -p "test*.py" -v
```

## DevOps Implementation

The project includes the following DevOps activities:

- Agile planning using GitHub Projects.
- REST API development and testing.
- Continuous Integration using GitHub Actions.
- Application security and CORS configuration.
- Docker containerization.
- Kubernetes deployment.
- Continuous Deployment using Tekton pipelines.

## Author

Avilash Ganeshacharya

## License

Apache License 2.0
