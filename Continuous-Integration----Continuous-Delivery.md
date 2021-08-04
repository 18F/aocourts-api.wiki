# CI / CD Pipeline

[[media/CI_CD.png]]

**Continuous integration** is the process of continually merging code from multiple contributors into a software project. One of the primary goals of continuously incorporating work into the project is reducing the risks of integration conflicts among developers working in parallel as well as the risks associated with introducing large change sets into a stable project. Successful continuous integration depends on strong tests to prevent changes from breaking existing functionality. 

**Continuous delivery** is the practice of frequently deploying code to a production or production-like environment. Deployments should be automated as much as possible to reduce toil and the risk of errors. By defining as much of the deployment process as possible in code we can make deployments repeatable and have a record of all changes to the deployment process. This also means that the team writing the code will be responsible for writing *deployable* code. Contributors to the project should understand that having code deploy successfully is part of their responsibility and part of the definition of done for any pull request.

## Automatic Actions

As currently set up, automated actions that support CI/CD happen during two events: 

- Pull Requests by developers (tests, security scans)
- Merges into the Main branch (tests, security scans, deploy)

These events are connected to [github workflows](https://docs.github.com/en/actions/reference/workflow-syntax-for-github-actions) defined in the [.github/workflows](https://github.com/18F/aocourts-api/tree/main/.github/workflows). We are using Github actions because they are free and available, but many other services such as [circleCI](https://circleci.com) exist and would work as well. Workflows can run on GitHub-hosted virtual machines, or on self-hosted machines. Currently, we are running on Github-hosted virtual machines. The test workflow also depends on a github-hosted PostgreSQL service that is started at the beginning of the tests and used for integration tests.

Each workflow is defined in a a yaml file. For example [run-api-tests-action.yml](https://github.com/18F/aocourts-api/blob/main/.github/workflows/run-api-tests-action.yml) demonstrates starting an environment with Python 3.8, installing the dependencies defined in [requirements.txt](https://github.com/18F/aocourts-api/blob/main/requirements.txt) and executing the tests located in the [app/tests](https://github.com/18F/aocourts-api/tree/main/app/tests) directory. Additionally, we pass in the connection string to the github-hosted Postgres server.

        with:
          python-version: 3.8
      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
      - name: Run Test Suite
        run: pytest app/tests
        env:
          DATABASE_URL_TEST: "postgresql://postgres:postgres@localhost:5432/postgres"

[Branch protection rules](https://docs.github.com/en/github/administering-a-repository/defining-the-mergeability-of-pull-requests/managing-a-branch-protection-rule) are defined in this repo that will not allow merges into the main branch unless the test suite passes. Additional tests and workflow can be defined for things like security scans, linting rules, and test coverage rules. 

## Getting from Github to Cloud.gov

[api-test-deploy.yml](https://github.com/18F/aocourts-api/blob/main/.github/workflows/api-test-deploy.yml) defines a workflow that checks out the repo, runs tests, and deploys to cloud.gov. Deploying to cloud.gov is relatively simple with the use of the [cg-cli-tools](https://github.com/cloud-gov/cg-cli-tools) github action. Note the use of `${{ secrets.CG_USERNAME }}`. Github needs to have credentials to push code to cloud.gov, but we **never** commit secrets into the repository. One solution is to use [Encrypted Secrets](https://docs.github.com/en/actions/reference/encrypted-secrets) provided by github. Secrets are one of the few pieces of configuration that are not defined in the repo itself.  

      - uses: actions/checkout@v2
      - name: Deploy to cloud.gov
        uses: cloud-gov/cg-cli-tools@main
        with:
          cf_api: https://api.fr.cloud.gov
          cf_username: ${{ secrets.CG_USERNAME }}
          cf_password: ${{ secrets.CG_PASSWORD }}
          cf_org: sandbox-gsa
          cf_space: mark.meyer

As you can see above this is currently deploying to a sandbox account. These accounts are limited, but useful for demonstrating and testing the features of cloud.gov. 

### Cloud.gov configuration
[manifest file](https://github.com/18F/aocourts-api/blob/main/manifest.yml) defines a few additional settings needed to configure the cloud.gov instance. This file defines related services such as the PostgreSQL Service and some options like the size of the instance.
Cloud.gov is based on Cloud Foundry; additional documentation is available at [Cloud Foundry](https://docs.cloudfoundry.org) 

### Starting everything
The cloud.gov instance will expect a [procfile](https://github.com/18F/aocourts-api/blob/main/Procfile) to instruct it what to do once the instance has been created and dependencies installed. Our profile points to a bash script, [run.sh](https://github.com/18F/aocourts-api/blob/main/bin/run.sh) that:

- Runs database migrations (using alembic)
- Starts a [gunicorn](https://gunicorn.org) / [uvicorn](https://www.uvicorn.org) runner that serves requests.

Anything else that needs to run *on the server*, should be specified in this script.

### PostgreSQL
Cloud.gov offers [relational database services](https://cloud.gov/docs/services/relational-database/). The API defined in this repository uses the service and expects it to be available and linked before deploying. This is not defined in this repo, but instead created using the cloud foundry CLI tool and issuing a command like:

    cf create-service aws-rds ${SERVICE_PLAN_NAME} ${SERVICE_NAME}

In order for the API instance to communicate with the database, it needs to be linked to the service using the [instructions here](https://docs.cloudfoundry.org/devguide/services/managing-services.html#bind). This typically is as simple as:

    cf bind-service my-app mydb

Once the database service is bound to the application it will provide a connection URL to the service by injecting a `DATABASE_URL` environment variable. This allows authentication to the database without the need to store credentials elsewhere. 