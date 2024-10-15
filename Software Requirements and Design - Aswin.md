# **Table of Contents**

1. [Introduction](#1-introduction)
2. [Assumptions, Constraints, Schedule and Design](#2-assumptions-constraints-schedule-and-design)
   - a. [Constraints](#a-constraints)
   - b. [Standards Imposed on the Solution](#b-standards-imposed-on-the-solution)
   - c. [Schedule](#c-schedule)
   - d. [Preferred Software Programming Languages](#d-preferred-software-programming-languages)
   - e. [Required Development Tools](#e-required-development-tools)
   - f. [Security Requirements](#f-security-requirements)
   - g. [Potential Risks](#g-potential-risks)
   - h. [Policy and Regulation](#h-policy-and-regulation)
3. [General System Description](#3-general-system-description)
   - a. [System Context](#a-system-context)
   - b. [System Environments and Modes](#b-system-environments-and-modes)
   - c. [Release Strategy and Environments Design](#c-release-strategy-and-environments-design)
4. [Functional Requirements](#4-functional-requirements)
5. [Interface Requirements](#5-interface-requirements)
6. [Data Management](#6-data-management)
7. [Non-functional Requirements](#6-non-functional-requirements)
   - a. [Security, Availability, Reliability, Recoverability, and Business Continuity](#a-security-availability-reliability-recoverability-and-business-continuity)
   - b. [Maintenance and Support](#b-maintenance-and-support)
   - c. [Performance, Capacity, and Scalability](#c-performance-capacity-and-scalability)
   - d. [Technical Reviews, Audits, and Walk-Through](#d-technical-reviews-audits-and-walk-through)
7. [Software Modelling](#7-software-modelling)
   - a. [Use Case and Sequential Model](#a-use-case-and-sequential-model)
   - b. [Class Model](#b-class-model)
   - c. [Database Modelling](#c-database-modelling)
8. [Software Quality Assurance (SQA) Requirements](#8-software-quality-assurance-sqa-requirements)
   - a. [Test Plan](#a-test-plan)

---

## **1. Introduction**

Welcome to the documentation of the bank account management system, a project with the IT development department at IE Bank Corp. This initiative was driven by the need to enhance our banking services and improve the user experience.

This documentation provides an overview of the development process and the solutions implemented to meet these goals. Thank you for exploring this journey into banking technology.

<img src="https://drive.google.com/uc?export=view&id=1w4AGpPzR_fyCddCmAmI5mkbctbKW_7AN" alt="IE Bank Corp Frontend" width="600"/>

<br/>

### **A. Product Description**

- **Why the software is being developed?**

    * The project focuses on enhancing IE Bank Corp's account management system, which currently has a weak architectural design. 
    * Key concerns from business analysts include missing features that hinder a smooth, user-friendly experience. 
    * This development aims to address these gaps and ensure the system's scalability for future growth.

- **Key Features and Capabilities**

    * **Brief overview of features includes :**

        a. User Information 

        b. Create a new account. 

        c. Search for a user with their ID. 

        d. Update user information with their ID. 

        e. Delete a user with their ID. 

    * **User Info Required for the Upgrade:**

        - Includes a homepage accessible from the root URL. 
        - Option for users to specify the country when creating a new bank account.

    * **User Acceptance Testing (UAT) Environment:**
        - The software now supports a dedicated testing environment replicating the production environment. This allows for thorough testing of new features before they are deployed to production.

    * **Version Control (leveraging Github Workflows):**
        - The application leverages GitHub workflows to improve the version control. This implementation ensures more efficient deployment processes.

- **Objectives (Software Project Goals)**

    *   Improve user experience by designing a user-friendly home page and adding supporting fields in bank account information.

    *   Address technical debt by applying industry best practices, including comprehensive unit and functional testing.

    *   Ensures a smooth transition from the UAT environment to production, enabling seamless deployment and operation.

<br/>

## **2. Assumptions, Constraints, Schedule and Design**

### **A. Constraints**

- **Azure Resource Deployment**: 

   - Follows Microsoft Azure deployment schemas and cloud-native best practices.
   - GitHub Actions orchestrates resource deployment, adhering to Azure’s formats.
   - High traffic periods on Azure led to resource deployment failures and delays, requiring resource management strategies for optimized deployment.

- **Time and Budget Constraints**:

   **a. Project Deadline**: 

   * Fixed delivery date: October 15th, 2023, 23:59.

   * Limited by the resource group assigned to developers.

   **b. Budget**: 

   * Operates within predefined limits (set by the instructor), considering resource allocation and licensing costs.

- **Tech Stack Constraints**:

    **a. Backend**: 
    
    * Flask for the backend.

    * PostgreSQL for persistent data storage.

    **b. Frontend**: 

   * Vue.js for building webpages and managing user interactions.
   
    **c. Infrastructure**:

   * Azure Bicep for managing resource deployment on the Azure cloud platform.

   * GitHub for version control and hosting code.
   
   * GitHub Actions for automating resource deployment.

- **Learning Curve**: 

   - Adoption of a new tech stack, including Flask, PostgreSQL, Vue.js, Azure Bicep, and GitHub, introduced a learning curve but enhanced knowledge and skills.

### **B. Standards Imposed on the Solution:**

- **Deployment**: 

   - Must be deployed on the Microsoft Azure cloud platform, following Azure's best practices for cloud-native applications.

   - Uses GitHub Actions for continuous integration and deployment, aligning with GitHub’s recommended workflows.

### **C. Schedule:**

- **Fixed Deadline**: 

   * October 15th, 2023, 23:59.


### **D. Preferred Software Programming Languages:**

- **Frontend**: 

   - Vue.js.

- **Backend**: 

   - Python with Flask.

### **E. Required Development Tools:**

- **Frontend Development**: 

   - Vue.js.

- **Backend Development**: 

   - Python with Flask.

- **CI/CD Workflows**: 

   - GitHub Actions.

### **F. Security Requirements:**

- **Compliance**: 

   - Follow Azure’s security protocols for secure data handling, access control, and encryption.

### **G. Potential Risks:**

- **Challenges**: 

   - Integration issues with Azure services.
   
   - Possible budget overruns.
   
   - Unforeseen issues with third-party libraries or services.

### **H. Policy and Regulation:** 

- **Compliance**: 

   - Adherence to data privacy, security policies, and other legal regulations.


## **3. General System Description**

### **A. System Context**

The **IE Bank System** project enhances an existing banking software as part of a larger system that integrates various technologies and services provided by **Microsoft Azure**. The project is not self-contained but operates within this larger ecosystem.

#### Front End:

- Developed using **Vue.js**.

- Responsible for presenting information and facilitating user interactions within the banking application.

#### Back End:

- Built with **Python's Flask framework**.

- Handles server-side logic, processes data, and interacts with the database.

#### Azure Platform:

- The project is hosted on **Microsoft Azure**, which provides cloud computing services for deploying, managing, and scaling the application.

- Azure is also used to deploy essential resources and integrate various services.

#### Database:

- **PostgreSQL** is used for structured data storage within the **Azure environment**, ensuring reliable data management and retrieval.

#### GitHub:

- The project utilizes **GitHub** for version control, issue tracking, and collaboration.

- **GitHub Actions** automates deployment processes and CI/CD workflows.

#### Integration:

- These components—**Vue.js**, **Flask**, **Azure**, **PostgreSQL**, and **GitHub**—work together to form a comprehensive banking system that ensures seamless operation, data management, and user interaction.

#### User Roles

The system stakeholders include:

- **End-users**: Create and manage their accounts.

- **Bank administrators**: Responsible for viewing and overseeing accounts.

- **IT Director**: Oversees system operations and technical management.

Currently, the system lacks advanced user permissions (such as login features), but future iterations plan to implement these capabilities for enhanced user control and security.

#### Security Measures

Security is a paramount concern, particularly when handling sensitive data like user passwords. To safeguard this information:

- **GitHub secrets and variables** have been implemented to protect sensitive details and ensure confidentiality.

- This approach enhances data security and privacy, ensuring that sensitive information remains protected.

#### Scalability

To ensure system scalability and responsiveness:

- Monitoring has been established for the **development** and **UAT (User Acceptance Testing)** environments to assess web application performance.

- Future improvements include:

   - **Content and query optimization**.

   - **Caching**, **load balancing**, and **database indexing** for enhanced performance and scalability.

### **B. System Environments and Modes**

#### High Level Architecture

The **Bank Account Management System** combines a **client-server model** with a **microservices architecture**, providing flexibility, modularity, and scalability for the platform. Below is a detailed overview of the system’s architecture:

#### Client-Server Model:

- **Frontend**: 

  - Developed using **Vue.js**, it handles user interactions and ensures a smooth, user-friendly interface.

- **Backend**: 

  - The server-side is powered by **Flask**, which manages business logic, processes HTTP requests, and interacts with the database.

#### Microservices Approach:

- The system is built with a **microservices architecture**, allowing for independent development, easy updates, and rapid adaptation to new banking requirements.

- **Vue.js**, **Flask**, and **Azure Bicep** function as modular components that can scale independently.

#### System Architecture Design:



<img src="https://drive.google.com/file/d/1zgYPkRU8MCISInS4W2T15vHFW33zC2NM/view?usp=drive_link" alt="IE Bank Corp System Architecture Design" width="600"/>

<br/>



- **Flask Application**:

  - Utilizes the **Flask** framework to handle incoming HTTP requests and process backend logic.
  
  - Accesses the **PostgreSQL** database using **Flask-SQLAlchemy** for efficient data storage and retrieval.

- **Resource Deployment**:

  - Implements **Infrastructure as Code (IaC)** using **Azure Bicep** to manage the deployment of resources to the Azure cloud 
  environment.
  
  - This approach ensures repeatable and efficient resource provisioning.

- **Database**:

  - The system uses **PostgreSQL** as the primary database, managed within the Azure environment.

  - **Flask-SQLAlchemy** is used to interface with the database for structured data management.

- **Testing**:

  - **pytest** framework is employed for testing the application, ensuring that code functions as expected.

  - **pytest-cov** is used to measure test coverage, providing insights into areas that require additional testing.

- **Communication Protocols RESTful API**:

  * The Vue.js frontend interacts with the Flask backend via RESTful APIs to manage user interactions. 
  
  * Axios is utilized to simplify HTTP requests, enabling smooth communication between the frontend and backend. 
  
  * POSTMAN was employed to test connections for GET, POST, DELETE, and PUT requests


The **Bank Account Management System** leverages a blend of traditional and modern architectural practices. By utilizing a **client-server model** combined with **microservices**, it achieves a modular, scalable, and user-focused platform. The integration 
of **Flask**, **Vue.js**, **Azure Bicep**, and **PostgreSQL** ensures a seamless and efficient workflow from frontend interactions to backend processing and resource deployment.


### **C. Release Strategy and Environments Design**

#### Release Strategy:

The application follows a **Continuous Integration/Continuous Deployment (CI/CD)** model, managed through **GitHub Actions**, ensuring seamless updates and deployment to the Azure cloud. The release process consists of three key phases:

1. **Development Phase**:

   - New features are developed, and new branches are created for individual work.

   - Code is submitted via pull requests for further review and testing.

2. **Code Review**:

   - The code undergoes a review through a pull request.

   - Automated tests are executed to ensure quality and functionality before approval.

3. **Merge and Deploy**:

   - Once tests pass and the code is approved, the updated branch is merged with the main branch and automatically deployed to Azure.

#### Environments:

1. **Local Environment**:

   - Used for local feature development and testing before cloud deployment.

2. **Development Environment**:

   - Deployed to the cloud with resource limitations to simulate real-world conditions.

   - Ideal for testing features in a more controlled cloud environment.

3. **User Acceptance Testing (UAT) Environment**:

   - Mirrors production-like scenarios for thorough testing without exposing the application to actual users.

   - Utilizes more powerful Azure resources compared to the development environment, ensuring performance under realistic conditions.


## **4. Functional Requirements**


#### 1. **User Account Creation**
- **Business Function**: Insert a new user account into the system.
- **Sources of Inputs**: Manual user input (name, currency, country).
- **Validation**: Ensure all fields are filled, currency is ISO-compliant, no duplicate accounts.
- **Processing**: Validate inputs, generate unique account number, store in database.
- **Outputs**: Confirmation of account creation or error message.

---

#### 2. **Account Viewing**
- **Business Function**: Display all active accounts in the system.
- **Sources of Inputs**: Data from the backend database.
- **Validation**: Exclude deactivated or deleted accounts.
- **Processing**: Execute database query, handle errors if database is unreachable.
- **Outputs**: List of accounts (name, number, balance, currency, status).

---

#### 3. **Account Deletion**
- **Business Function**: Remove a selected user account from the system.
- **Sources of Inputs**: User selection from frontend.
- **Validation**: Ensure the account exists and has no dependencies.
- **Processing**: Confirm deletion, remove from database, handle failed attempts.
- **Outputs**: Deletion confirmation or error message.

---

#### 4. **User Information Update**
- **Business Function**: Update specific user details like name or country.
- **Sources of Inputs**: User-provided information.
- **Validation**: Ensure valid entries, ensure account exists.
- **Processing**: Update database, handle connectivity or validation errors.
- **Outputs**: Confirmation of update or error message.

---

#### 5. **Account Retrieval by ID**
- **Business Function**: Fetch specific account details using the account ID.
- **Sources of Inputs**: Manually input account ID.
- **Validation**: Ensure the account is valid and active.
- **Processing**: Query backend database, handle invalid IDs.
- **Outputs**: Display account details or error message.

---

#### 6. **Transaction History Viewing**
- **Business Function**: Display a list of transactions for a specific account.
- **Sources of Inputs**: Selected account ID.
- **Validation**: Ensure valid account selection.
- **Processing**: Fetch transactions from the database.
- **Outputs**: Display transaction history.

---

#### 7. **Account Search**
- **Business Function**: Search accounts by criteria such as name, ID, country, or currency.
- **Sources of Inputs**: User input search query.
- **Validation**: Ensure search terms are valid and correspond to existing accounts.
- **Processing**: Execute search query, handle errors for no matches.
- **Outputs**: Display search results or 'no matches found' message.

---

#### 8. **Fund Transfers**
- **Business Function**: Transfer funds between two accounts.
- **Sources of Inputs**: User-selected account details (sender, receiver) and amount.
- **Validation**: Ensure valid accounts, sufficient balance in sender's account.
- **Processing**: Deduct from sender, credit to receiver, handle errors if transfer fails.
- **Outputs**: Confirmation or error message for transfer.

---

#### 9. **Financial Report Generation**
- **Business Function**: Generate financial reports for accounts.
- **Sources of Inputs**: User-provided report criteria (date range, accounts).
- **Validation**: Ensure valid input criteria and accounts exist.
- **Processing**: Query database for data, format report.
- **Outputs**: Downloadable PDF or CSV reports.

---

#### 10. **Balance Inquiry**
- **Business Function**: Retrieve the current balance of a specific account.
- **Sources of Inputs**: User-selected account.
- **Validation**: Ensure valid and active account.
- **Processing**: Query database for balance.
- **Outputs**: Display account balance.

---

#### 11. **Country Addition for Account**
- **Business Function**: Add a country field during account creation.
- **Sources of Inputs**: Manually entered country code (ISO 3166).
- **Validation**: Ensure valid country code.
- **Processing**: Update account details.
- **Outputs**: Success or error message.

---

#### 12. **Currency Addition for Account**
- **Business Function**: Add a currency field during account creation.
- **Sources of Inputs**: Manually entered currency code (ISO 4217).
- **Validation**: Ensure valid currency code.
- **Processing**: Update account details.
- **Outputs**: Success or error message.

---

#### 13. **Name Addition for Account**
- **Business Function**: Add a name field during account creation.
- **Sources of Inputs**: User-provided name.
- **Validation**: Ensure the name is valid and not empty.
- **Processing**: Insert the name for the account.
- **Outputs**: Confirmation of success or error message.

---

#### 14. **Account Status Check**
- **Business Function**: Check if an account is active or inactive.
- **Sources of Inputs**: User inputs account ID.
- **Validation**: Ensure the account exists.
- **Processing**: Query the account status from the database.
- **Outputs**: Display account status.

---

#### 15. **Deposit Funds**
- **Business Function**: Deposit funds into an account.
- **Sources of Inputs**: User-provided account ID and deposit amount.
- **Validation**: Ensure the deposit amount is positive and the account is valid.
- **Processing**: Add the amount to the account balance.
- **Outputs**: Confirmation of a successful deposit.

---

#### 16. **Fund Withdrawal**
- **Business Function**: Withdraw funds from an account.
- **Sources of Inputs**: User-provided account ID and withdrawal amount.
- **Validation**: Ensure sufficient balance and valid account.
- **Processing**: Deduct the amount from the account balance.
- **Outputs**: Confirmation of successful withdrawal.

---

#### 17. **Invalid Operation Error Handling**
- **Business Function**: Display error messages for failed operations.
- **Sources of Inputs**: User actions triggering invalid operations (e.g., incorrect data).
- **Validation**: Identify the type of invalid input.
- **Processing**: Trigger error handling routines.
- **Outputs**: Display error message.

---

#### 18. **Session Timeout**
- **Business Function**: Automatically log users out after inactivity.
- **Sources of Inputs**: User session data.
- **Validation**: Set a 15-minute timeout period.
- **Processing**: Monitor activity and log users out after inactivity.
- **Outputs**: Redirect to the login page.

---

#### 19. **Account Sorting and Filtering**
- **Business Function**: Arrange and filter accounts by balance, currency, or status.
- **Sources of Inputs**: User-selected sorting criteria.
- **Validation**: Ensure valid sorting criteria.
- **Processing**: Query the database and return sorted accounts.
- **Outputs**: Display sorted accounts.

---

#### 20. **Currency Support Verification**
- **Business Function**: Verify which currencies are supported.
- **Sources of Inputs**: User selects from a list of available currencies.
- **Validation**: Only supported currencies should be displayed.
- **Processing**: Query configuration file for supported currencies.
- **Outputs**: Display supported currencies.


## **5. Interface Requirements**

### Main Interfaces in the Project

#### 1. **Frontend User Interface (Vue.js)**

- **Function**: Provides a user-friendly interface for bank customers to interact with the system. Includes components such as:
  - **User Registration Interface**: Allows users to create accounts with fields for name, currency, and country. Built with Vue and styled with CSS. Provides clear instructions and error messages.
  - **Account Viewing Interface**: Enables bank administrators to view account details in a structured, well-organized manner.
  - **Connection Testing Button**: Visible button for users to test the connection with the backend, providing prompt feedback on connection status.

#### 2. **RESTful API Interface (Flask)**

- **Function**: Acts as the communication bridge between the frontend and backend.
  - **Methods**: Defines RESTful endpoints for **GET**, **POST**, **PUT**, and **DELETE** requests.
  - **Purpose**: Facilitates account-related operations by handling requests and responses using Flask and SQLAlchemy.

#### 3. **Database Interface (PostgreSQL via Flask-SQLAlchemy)**

- **Function**: Manages interactions between the backend and the PostgreSQL database.
  - **Operations**: Supports reading, updating, creating, and deleting data.
  - **Tools**: Flask-SQLAlchemy is used to facilitate database queries, data retrieval, and manipulation.

#### 4. **Azure Cloud Interface**

- **Function**: Manages the interaction between the application and the Azure cloud platform.
  - **Operations**: Handles resource deployment and management via **Azure CLI** or **Azure portal**.
  - **Purpose**: Hosts all application resources, ensuring scalability and cloud-native integration.

#### 5. **GitHub Interface**

- **Function**: Provides version control and collaboration tools for developers.
  - **Operations**: Manages repositories for different components of the application, allowing for code reviews, pull requests, and versioning.
  - **Purpose**: Ensures streamlined development, branching, and automated deployment through **GitHub Workflows**.

#### 6. **Testing Interface (Pytest)**

- **Function**: Ensures code quality and functionality through unit testing.
  - **Operations**: Includes test cases, fixtures, and assertions to validate various aspects of the application.
  - **Purpose**: Facilitates continuous testing to ensure the system meets specified functional criteria.


## **6. Data Management**







## **7. Non-functional Requirements**




<!-- TODO: describe 20 functional requirements. These requirements should describe high-level business functions performed by the system. Each requirement should be uniquely numbered and identified for traceability.  
- Describe engineering algorithms and business rules to be used in general terms  
- Describe sources of inputs (manual data entry, read files, etc.) 
- Describe the range of validity of input and validation  
- Describe any processing requirements: such as validity checks, sequence of operations, error handling, or responses to abnormal situations and degraded operations  
- Describe the outputs required: such as report formats, plotting, etc. 
- Requirements Traceability Matrix: A Requirements Traceability Matrix (RTM) helps track the requirements and features of the software throughout the software process.
-->

### Non-functional requirements

#### Security

<!-- TODO: describe 5 non functional requirements for application system security controls applied for each environment;

Reference links:
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview-security
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-security
-->

#### Availability and reliability

<!-- TODO: describe 5 non functional requirements for system availability, which is the time when the application must be available for use and times that are most acceptable for maintenance; and for system reliability, which is the probability that the system will operate without failure over a specified time period. Reliability aims to minimize system failures and downtime, while availability aims to maximize operational time.

Reference links:
- Service Level Agreements (SLA) for Azure Services: https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services?lang=1
- Product availability: https://azure.microsoft.com/en-us/explore/global-infrastructure/products-by-region/
- Azure reliability documentation: https://learn.microsoft.com/en-us/azure/reliability/overview
- Reliability guides by service: https://learn.microsoft.com/en-us/azure/reliability/overview-reliability-guidance
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server

-->

#### Recoverability

<!-- TODO: describe 5 non functional requirements for system recoverability, which is the ability to restore the system to a specified operational level after a disaster or other failure. Recoverability aims to minimize the time and data lost during a system failure.

Reference links:
- Disaster recovery overview: https://learn.microsoft.com/en-us/azure/reliability/disaster-recovery-overview
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server
-->

#### Business Continuity

<!-- TODO: describe 5 non functional requirements for business continuity, which is the ability of an organization to maintain essential functions during, as well as after, a disaster has occurred. Business continuity aims to minimize the impact of a disaster on the organization.

Reference links:
- Business Continuity Management Program: https://learn.microsoft.com/en-us/azure/reliability/business-continuity-management-program
-->

#### Cost management

<!-- TODO: describe 5 non functional requirements for cost management, which is the process of planning and controlling the budget of a project or business. Cost management aims to minimize the cost of the project or business.

Reference links:
- Gets started: Manage cloud costs: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/get-started/manage-costs
- Azure App Service: https://azure.microsoft.com/en-us/pricing/details/app-service/linux
- PostgreSQL: https://azure.microsoft.com/en-us/pricing/details/postgresql/flexible-server/
-->

#### System maintenance and support

<!-- TODO: describe 5 non functional requirements for system maintenance and support, which is the process of maintaining and supporting the system for end users in production. System maintenance and support aims to minimize the time and effort required to maintain and support the system.

Reference links:
- Azure Monitor overview: https://learn.microsoft.com/en-us/azure/azure-monitor/overview
- Azure Application Insights overview: https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview
- Overview of Log Analytics in Azure Monitor: https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview
- Apply design principles and advanced operations: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/design-principles
- Workload operations in cloud management: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/considerations/workload

-->

## Software modelling

### Use Case and Sequential model

<!-- TODO: Add at least 3 use case and sequence diagram/s and explain each use case. This sample table can be useful to qualify each use case.

| Use Case Name | Register User |
| --- | --- |
| Summary | In order to get personalized or restricted information, place orders or do other specialized transactions a new user must register a username and password.
| Basic Flow |  <ol><li> The use case start when a user indicates that he wants to register.</li><li>The system requests a username and password.</li><li>The user enters a username and password.</li><li>The system checks that the username does not duplicate any existing registered usernames.</li><li>The system requests a name (*), street, city, state, zipcode(*), phone and email address. Items marked by (*) are required.</li><li>The user enters the information.</li><li>The system determines the user's location and access level and stores all user information.</li><li>The system executes use case Register Preferences.</li><li>The system starts a login session and displays a welcome message based on the user's preferences.</li></ol>
| Alternative Flows | <ul><li>Step 4: If the username duplicates an existing username the system displays a message and the use case goes back to step 2.</li><li>Step 5: If the user does not enter a required field, a message is displayed and the use case repeats step 4.
| Extension Points | Register Preferences
| Preconditions | none |
| Postconditions | The user can now obtain data and perform functions according to his registered access level.
| Business Rules | <ul><li>A registered user's location is the SBE location nearest his zip code.</li><li>Access levels are</li><ul><li>0: A user can access only data classification 0</li><li>1: The user can access data classification <= 1</li><li>2: The user can access data classification <= 2</li></ul></li></ul><br/>The default access level is 0

Reference links:
- Visual paradigm: https://online.visual-paradigm.com/app/diagrams/

-->

### Entity relationship diagram

<!-- TODO: Add an entity relationship diagram that represents the data model of the system. -->

### Data flow diagram

<!-- TODO: Add a data flow diagram that represents the data flow of the system. -->

## Design

### Infrastructure Architecture design

<!-- TODO: Draw a diagram that depicts the infrastructure architecture design of the system for each environment. Below, provide a description of all the necessary components, include a description of the configuration that will be enabled for each infrastructure component.

Reference links:
- Basic web application: https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/basic-web-app
- Scalable web and mobile applications using Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/scalable-web-and-mobile-applications-using-azure-database-for-postgresql
- Azure Well-Architected Framework perspective on Azure App Service (Web Apps): https://learn.microsoft.com/en-us/azure/well-architected/service-guides/app-service-web-apps
- Azure Well-Architected Framework review - Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/well-architected/service-guides/postgresql
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/service-overview
-->

### GUI mockups
<!-- TODO: Provide sketches of how the User Interface would be structured, along with any styling details(fonts, color palette, etc).

There should be a mockup for every different view in the application
-->

### Environments design

<!-- TODO: Describe the environments the proposed system requires: local development environment, cloud  development environment and user acceptance test environment.

Describe the purpose of each environments and the components they are made of.
-->

### Release strategy

<!-- TODO: Describe how you have designed your release strategy. Include a description of the elements you need in order to deploy your code and infrastructure to each of the environments you have defined.
-->

## Software Quality Assurance (SQA)

### Test plan

<!-- TODO: The following Test Plan sections contain a project-specific description of testing for this project.
- Testing Approach: A general overview of the plan for testing the entire system is given here. Included are how each major group of software features will be tested, major testing activities, techniques, and testing tools to be used.
- Tests to be Performed: This describe a detailed explanation of the tests that have been planned for the product.

Given the limited time and resources available for testing in this assignment, limit the scope to the tests to be performed on the backend API
-->
