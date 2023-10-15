Welcome to the BP_INFRA wiki!

### Welcome to the BP_FE Wiki!

In this wiki, we will be discussing the project, its components, work flow, and content of the IE Bank Corp App - Software Requirements Specification Document.

### Table of Contents
1. [Introduction and Brief Overview](#introduction-and-brief-overview)
2. [Constraints](#constraints)
3. [General System Description](#general-system-description)
4. [Requirements](#requirements)
5. [Software Modeling](#software-modeling)
6. [SQA Requirements](#sqa-requirements)
7. [Further Comments](#further-comments)

### Introduction and Brief Overview

#### Purpose of Bank
The purpose of this Bank is to provide customers with a user interface that allows them to create an account, choose the currency they would like to use, and pick the country the account is located in. Wow! How sophisticated!

#### Technologies Implemented
This project uses a myriad of technologies to bridge together the front end, the infrastructure, and the back end. Azure Resources were deployed into a resource group, and Github was used as the main platform to connect the project development to Azure.

### Constraints

#### Schedule
The project has a set deadline of October 15th at 1159pm. By this time, it should be fully functional and documented.

#### Resource Use Budget
This project was done by many different software developers. An Azure Resource Group was created by the professor. Each software developer had to assign themselves their own alias to implement the resources and choose their own Azure region to deploy said resources. The resources were refreshed every day.

#### Frameworks Implemented

- **User Interface (Vue.js):**
   - *Role:* Managing the user interface and enhancing user experience.
   - *Communication:* Interacts with the backend using RESTful API connections.

- **Server-side (Flask):**
   - *Role:* Overseeing the execution of business operations, API endpoints, and handling of data.
   - *Communication:* Offers RESTful APIs to the user interface and connects with the PostgreSQL data storage through SQL queries.

- **Data Storage (PostgreSQL):**
   - *Role:* Holds all continuous data, including user profiles, transaction records, and account details.
   - *Communication:* The Flask backend accesses it through SQL queries.

- **Azure Cloud Ecosystem:**
   - *Role:* Serves as the hosting environment for the app and supplies computational power. Utilizes Azure’s online portal and Infrastructure as Code (IaC) for handling resources.
   - *Communication:* Resources are administered via Azure’s online portal, CLI, and Bicep programming language for IaC.

- **GitHub & GitHub Actions:**
   - *Role:* Enables version tracking and automates the processes of testing and deployment.
   - *Communication:* Operations are conducted through GitHub’s online interface and Git instructions.

#### Security Requirements

- **Risks:** The app is relatively insecure because it allows immediate admin access; there is no scale of privileges.
- **Regulations:** There are no specific policies and regulations for the app as per the manual provided by the IT director.

### General System Description

#### System Architecture Design
The user accesses the banking system via a browser, which then accesses the MainPage Vue app via the RESTful API. The Backend Flask app is accessed, which in turn has access to the Azure Cloud, the PostgreSQL Database, and Github.

#### Release Strategy & Environments Design
The software follows a CI/CD workflow, facilitated by GitHub Actions, ensuring automatic testing and deployment of changes made to the repository to the Azure cloud platform.

1) Feature Development: In this stage, developers collaborate on individual feature branches, initiating pull requests upon the completion of each feature.
2) Evaluation of Code: Every pull request is subjected to a review process. A series of automated tests, including unit tests, are executed to validate the quality and integrity of the code.
3) Integration & Deployment: After securing approval, the modifications are integrated into the main branch. This action activates an automated process that deploys the updates to the Azure cloud platform.



### Requirements
- Functional
- **View Accounts**
- **Delete Accounts**
- **Home Page Display, routes to the skull and accounts page**
- **Add a country to an account**

- Interface
- **Web UI for users to interact (albeit primitively) with the application**
- **Database interface supports PostgreSQL to create, read update, and delete accounts.**
- **Developers interact with GitHub's interface in order to download, deploy, and upload files from various repositories. GitHub actions are responsible for deploying workflows found in .yml files.**
- **Azure services allow a developer to upload their file systems to a resource group and use them on the web.**
- System Maintenance and Support
- **Updates, including feature enhancement and security patches.**
- **Documentation allows for a reader to gain insight on the workings of the software.**

### Software Modeling

#### Flow of Events
- Accessing bank's home page
- **User opens their browser and types in URL.**
- **The frontend which the user interacts with requests account data from the app's backend.**
- **The backend, which is connected to the database, reads information. The database returns information read.**
- **The backend sends information about accounts to the respective /accounts route.**

- Adding a new account
- **The user adds a new account through pressing the 'Add New Account' button and fills in the required fields.**
- **Frontend sends the data to the backend, which is connected to the database. The database logs the information and verifies that the account has been added.**
- **The backend confirms that the account has been added to the frontend.**
- **The page reloads with the updated accounts, displaying a message which reads "Account created successfully!**
- Accessing the skull
- **The user clicks on the 'Skull' button.**
- **The user is sent to the 'Skull' page and reads its conents.**

#### Database and Class Model
- Class Model, Class: `Account`

**Attributes:**

1. **`account_name`**: 
   - **Type:** `varchar`
   - **Description:** Represents the name associated with the account.

2. **`account_number`**: 
   - **Type:** `varchar`
   - **Description:** Represents a unique identifier or number for the account.

3. **`account_balance`**: 
   - **Type:** `float`
   - **Description:** Denotes the amount of money present in the account.

4. **`account_currency`**: 
   - **Type:** `varchar`
   - **Description:** Specifies the type of currency used for the account, such as USD, EUR, GBP, etc.

5. **`account_country`**: 
   - **Type:** `varchar`
   - **Description:** Indicates the country where the account is based or registered.

6. **`account_status`**: 
   - **Type:** `varchar`
   - **Description:** Signifies the current status of the account, such as "active", "inactive", "suspended", etc.
**
- Database Model
### Database Model

#### Main Entity: `Account`

**Entity Details:**

1. **`account_name`**: 
   - **Description:** Represents the name associated with the account.

2. **`account_number`**: 
   - **Description:** Represents a unique identifier or number for the account.

3. **`account_balance`**: 
   - **Description:** Denotes the amount of money present in the account.

4. **`account_currency`**: 
   - **Description:** Specifies the type of currency used for the account.

5. **`account_country`**: 
   - **Description:** Indicates the country where the account is based or registered.

6. **`account_status`**: 
   - **Description:** Signifies the current status of the account.


### SQA Requirements

#### Quality Plan
- Test Plan and Approach.
The test plan included adding some functional and unit tests to the code to ensure that it was working properly. Tests were added to 'test_routes.py' and 'test_model.py'. The tests I added can be found below:
- **Functional Tests**
- ***def test_account_deletion(testing_client): ensures that an account can be deleted.***
- **def test_get_account(testing_client): sends a GET request to the database.**
- **Unit Test**
- ***def test_account_deactivated(): attempts to deactivate a dummy account.***


### Further Comments

Working with GitHub Workflows was very frustrating. I had to make so many repos because my VSC was not communicating well with my GitHub web application. I wouldn't be surprised if I found gray hairs in my scalp later in the week. Even still, finishing the project feels nice. Until the midterm!
