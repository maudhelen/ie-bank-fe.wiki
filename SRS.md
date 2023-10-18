# 1. Introduction
This document serves as the Software Requirement Specification (SRS) for the IE Bank Application system. It introduces essential documentation for a system that lacked these resources previously and outlines newly added features. The existing system lacked the capability to securely store user data persistently, a homepage to welcome users, and scalability based on demand.

## Important Features Added
- Home Page: A welcoming homepage for users upon launching the application, providing access to various components.
- Country Field: A new feature allowing segmentation of customers and gathering additional user information.
- User Acceptance Testing (UAT) Environment: A testing environment mirroring the production setup, enabling the testing of new features before deploying them to a production environment.
- Monitoring with Azure: Utilizing Azure Monitor and Application Insights to gain insights into different parts of the website.
- GitHub Actions: Implementing automated branch-based workflows for efficient code management and productivity.

In summary, this project aims to enhance the IE Bank System, making it more reliable, easier to manage, introducing new features, optimizing workflows, and resolving any issues it may have.

# 2. Constraints
## Standard Constraints
- The system's resources are deployed on Microsoft Azure, requiring adherence to Azure's resource deployment schemas and cloud-native best practices. 
- GitHub Actions are responsible for deploying resources to Azure, following specific formats.

## Time and Budget Constraints
The project's deadline for delivery is set for October 15th at 11:59 PM. The development is limited by the allocated resource group.

## Required Tools
The project utilizes various technologies depending on the application's component:

- Backend: Python with the Flask Framework, along with a PostgreSQL database for data storage.
- Frontend: Developed with Vue.js for creating webpages and handling backend requests.
- Infrastructure: Utilizes bicep technologies for resource deployment to Azure.
- Code Repository: GitHub stores all application code, and GitHub Actions automates resource creation and deployment to Azure.
- Azure serves as the cloud platform for hosting application resources.

# 3. General System Description
## a. System
- The IE Bank application is not a self-contained system but interacts with different resources from various sources. It interacts with a PostgreSQL database, the Azure Cloud Platform for resource management, and more.

## Components
- Frontend: Developed using Vue.js to enable user interactions within the application.
- Backend: Written in Python, mainly using Flask, to manage API calls from the frontend to the database via RESTful APIs.
- Database: Utilizes a PostgreSQL database for persistent data storage.
- Azure Cloud Platform: Hosts application resources and provides valuable insights.
- GitHub: Stores all application code, facilitates version control, and supports automated deployment via GitHub Workflows.

# b. System Architecture Design
For the backend, the system follows a modular architecture, adhering to RESTful API design principles. It consists of four main components:

1. Flask Application: The primary backend component responsible for handling HTTP requests.
2. Database: Utilizes a PostgreSQL database interacted with through Flask-SQLAlchemy via the psycopg2 library for persistent data storage.
3. Configuration: Utilizes python-dotenv for loading environment variables, settings, and secrets.
4. Testing: Employs the pytest framework for unit testing, with pytest-cov providing coverage analysis.
5. A high-level diagram illustrates the interaction of these components.

![Database](https://github.com/maudhelen/ie-bank-fe/blob/main/images/ie-bank-app.png)


## c. Release Strategy & Environments Design
### 1. Release Strategy

The application follows a Continuous Integration / Continuous Deployment (CI/CD) model using GitHub Actions. This model streamlines the deployment of the latest resources to the Azure cloud. The release strategy encompasses three main phases:

- Development Phase: Code development, feature implementation, and branch creation for work submitted via pull requests.
- Code Review: Pull request reviews ensure that code changes are verified and pass through automated tests.
- Deployment: Workflows are designed to merge changes from different branches into the main branch and deploy them to the Azure Cloud.

### 2. Environments

- Local Environment: Used for local development and testing.
- Development Environment: Designed for deploying code to the cloud on a limited scale.
- User Acceptance Environment: Enables testing of the application in a production-like setting without reaching actual users. It utilizes more powerful Azure resources than the Development Environment.

# 4. Functional Requirements
## Current Features
The system currently supports the following features:

- Addition of new account to the system.
- Querying for a specific account based on their UID (Account ID).
- Updating specific user information based on their UID.
- Deleting a specific user from the system based on their UID.

## New Features
In addition to the current features, new features have been introduced:

- A Home Page that greets users when they access the application.
- The inclusion of a country field in all user accounts.

## Sources of Inputs
- User Inputs: Made through forms on the website, for accessing webpages, creating new users, or editing existing user names.
- API Calls: Backend API endpoints for interactions with the database.

## Input Validation
Account Fields:
- During account creation, the name, currency, and country fields must be filled, with the currency field only accepting '$' or '€' as valid inputs for account creation.
- When editing an account username, the name must have a minimum length of one character for the update to proceed.

## Processing Requirements
- Database Operations: The PostgreSQL database handles read, create, update, and delete operations related to user accounts.
- Error Handling: Proper error messages are displayed when an operation fails to complete.

## Outputs
- Account Information: Displays relevant account information as requested.
- Error Messages: Displays appropriate error messages when necessary.

# 5. Interface Requirements
## Main Interfaces
1. Web User Interface: The primary interface for user interaction with the application, developed using Vue.js and CSS. It allows users to access information about different accounts.
2. RESTful API: Acts as the bridge between the backend and frontend, facilitating the exchange of information. This API handles requests and responses for various functionalities concerning user accounts, implemented using Flask and SQLAlchemy.
3. Database Interface: Directly interacts with the PostgreSQL database to perform read, update, create, and delete operations related to user accounts.
4. Azure Cloud Interface: Manages all the resources required for the application, hosted on Azure. It allows for resource management using the Azure CLI or the Azure portal.
5. GitHub Interface: Hosts all application code in different repositories, properly named based on the components they manage. GitHub provides version control, code review capabilities, and automated deployment through GitHub Workflows.

# 6. Non-functional Requirements
## a. System Maintenance and Support
### Maintenance Requirements

- Regular Updates: The system will undergo maintenance during the development of new requirements to ensure functionality and compatibility across all components.
- Monitoring: Azure Application Insights and Azure Monitor provide real-time monitoring, offering notifications based on predefined thresholds, such as website traffic.

### Support Requirements

- Documentation: Comprehensive documentation is provided and continuously maintained to offer clear instructions for external environment development and to address functionality issues.

# 7. Software Modeling
## a. Use Case and Sequential Model
### Access to the Home Page:

- Use Case: Access to the home page.
- Summary: Users access the IE Bank Homepage, providing access to the skull component or the accounts component.
- Basic Flow:
1. The user opens and loads the application.
2. If the user clicks on the Skull component, the database information is loaded into the website.
3. If the user clicks on the Accounts component, the system fetches all user information via its API, displaying all users in the database.

### Add New Account:

- Use Case: Adding new accounts to the system.
- Summary: Users add a new account to the bank system with all the required information.
- Basic Flow:
1. Inside the accounts page, the user clicks on the add account component.
2. The frontend presents a form for the user to fill.
3. Once the form is filled, the frontend sends the request to create a new user to the backend via its API.
4. The backend responds with the corresponding code for the successful addition of the user.
5. The frontend sends a new call to the backend to fetch all users inside it.
6. The frontend receives the new information and displays all the users accordingly.

### Editing an Account's Name:

- Use Case: Editing the name of an existing account.
- Summary: Users can edit the account name of an existing account.
- Basic Flow:
1. The user clicks on the edit component of an existing account.
2. A form is provided to the user to edit the name.
3. The user supplies a new name for that account and clicks on the update component.
4. Validation checks if the new name provided is valid.
5. If the provided name is valid, the frontend updates the name and sends a request to the backend.
6. The backend, via the API calls, updates the name.

# b. Class Model
The class model encompasses the Account class, which is the only class within the application. The Account class has six attributes:

1. Account_name
2. Account_country
3. Account_number
4. Account_balance
5. Account_currency
6. Account_status

It is noteworthy that the account_number is a 20-character integer composed of random numbers, ensuring each account has a unique identifier.

# c. Database Modeling
The database modelling for this project is relatively straightforward. There is one primary table responsible for storing account information, with the following attributes:

1. Account_name type string
2. Account_country type string
3. Account_number type int
4. Account_balance type float
5. Account_currency type char
6. Account_status type string

# 8. Software Quality Assurance (SQA) Requirements
## Test Plan
The testing plan aligns with the requirements mentioned for the development of the application. The goal of the tests is to ensure quality and reliability across the new features. Two main approaches are utilized for testing: Unit tests and Functional tests.

## a. Unit tests:
**1. test_create_account:**

-Description: This test checks the initialization of an Account model.
- Steps:
1. GIVEN a Account model
2. WHEN a new Account is created
3. THEN check that the name, account_number, balance, currency, country, status, and created_at fields are defined correctly.

**2. test_account_initial_balance:**

- Description: This test checks that the initial balance of a new Account is set to 0.0.
- Steps:
1. GIVEN a new Account
2. WHEN a new Account is created
3. THEN check that the initial balance is 0.0.

**3. test_account_default_status:**

- Description: This test checks that the default status of a new Account is 'Active'.
- Steps:
1. GIVEN a new Account
2. WHEN a new Account is created
3. THEN check that the default status is 'Active'.

## b. Functional tests

**1.test_get_accounts:**

- Description: This test checks the response when the '/accounts' page is requested via a GET request in a Flask application.
- Steps:
1. GIVEN a Flask application
2. WHEN the '/accounts' page is requested (GET)
3. THEN check that the response status code is 200.

**2. test_dummy_wrong_path:**

- Description: This test checks the response when an undefined path ('/wrong_path') is requested via a GET request in a Flask application.
- Steps:
1. GIVEN a Flask application
2. WHEN the '/wrong_path' page is requested (GET)
3. THEN check that the response status code is 404.

**3. test_create_account:**

- Description: This test checks the response when the '/accounts' page is posted to (POST) in a Flask application.
- Steps:
1. GIVEN a Flask application
2. WHEN the '/accounts' page is posted to (POST)
3. THEN check that the response status code is 200.

**4. test_get_account_details**:**

- Description: This test checks the response when the details of an account with ID 1 are requested via a GET request in a Flask application.
- Steps:
1. GIVEN a Flask application
2. WHEN the '/accounts/1' page is requested (GET) to view details of an account with ID 1
3. THEN check that the response status code is 200.

**5. test_update_account:**

- Description: This test checks the response when the details of an account with ID 1 are updated via a PUT request in a Flask application.
- Steps:
1. GIVEN a Flask application
2. WHEN the '/accounts/1' page is posted to (PUT) to update details of an account with ID 1
3. THEN check that the response status code is 200.