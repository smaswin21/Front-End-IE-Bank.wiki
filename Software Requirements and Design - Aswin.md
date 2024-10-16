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
7. [Non-functional Requirements](#7-non-functional-requirements)
   - a. [Security](#a-security)
   - b. [Availability and Reliability](#b-availability-and-reliability)
   - c. [Recoverability](#c-recoverability)
   - d. [Business Continuity](#d-business-continuity)
   - e. [Cost Management](#e-cost-management)
   - f. [System Maintenance and Support](#f-system-maintenance-and-support)
8. [Software Modelling](#8-software-modelling)
   - a. [Use Cases and Sequential Model](#a-use-case-and-sequential-model)
   - b. [Entity Relationship Diagram](#b-entity-relationship-diagram)
   - c. [Data Flow Diagram](#c-data-flow-diagram)
9. [Design](#9-design)
   - a. [Infrastructure Architecture Design](#a-infrastructure-architecture-design)
   - b. [GUI Mockups](#b-gui-mockups)
   - c. [Release Strategy](#c-release-strategy)
   - d. [Environment Design](#d-environment-design)
   - e. [Git Workflow Strategy](#e-git-workflow-strategy)
10. [Software Quality Assurance (SQA) Requirements](#10-software-quality-assurance-sqa-requirements)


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

![IE Bank Corp System Architecture Design](https://drive.google.com/uc?id=1zgYPkRU8MCISInS4W2T15vHFW33zC2NM)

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


### **a. Data Management Requirements**

Effective data management is critical for the bank account management system to ensure data integrity, security, and compliance with regulatory standards. The system must handle sensitive financial information reliably and efficiently, supporting both operational needs and analytical processes.

#### **a.1 Primary Data Sources**

- **User Interactions:**
  - **Frontend Application:** Captures user inputs for creating, viewing, updating, and deleting bank accounts.
- **Backend Services:**
  - **API Endpoints:** Facilitate communication between the frontend and the database, handling CRUD operations for account data.
- **External Services:**
  - **Azure Services:** Manage infrastructure-related data and configurations.

#### **a.2 Data Repositories**

- **Azure PostgreSQL Flexible Server:**
  - **Purpose:** Serves as the primary relational database for storing bank account information.
  - **Configuration:**
    - **Tier:** Burstable
    - **SKU:** Standard_B1ms
    - **Specifications:** 1 vCore, 2 GiB memory, 640 max IOPS
- **SQLite (Local Development):**
  - **Purpose:** Facilitates local development and testing by providing a lightweight database solution.
- **Version Control Repositories:**
  - **Frontend:** [ie-bank-fe](https://github.com/IE-BCSAI-2024/ie-bank-fe)
  - **Backend:** [ie-bank-be](https://github.com/IE-BCSAI-2024/ie-bank-be)
  - **Infrastructure:** [ie-bank-infra](https://github.com/IE-BCSAI-2024/ie-bank-infra)

### **b. Data Retention**

- **Retention Policy:**
  - **Active Data:** Retained indefinitely for ongoing operations and real-time processing.
  - **Inactive Data:** Archived after 7 years in compliance with banking regulations.
- **User Data:**
  - **Account Information:** Retained as long as the account is active or until the user requests deletion.
  - **Transaction History:** Retained for a minimum of 10 years to meet legal and auditing requirements.

### **c. Data Archival**

- **Archival Strategy:**
  - **Automated Archival:** Implement automated scripts to transfer inactive data from the primary PostgreSQL database to Azure Blob Storage.
  - **Compression:** Archive data in compressed formats to optimize storage usage.
- **Access Control:**
  - **Restricted Access:** Ensure archived data is accessible only to authorized personnel for compliance and auditing purposes.
- **Retention Compliance:**
  - **Regulatory Adherence:** Ensure archival processes comply with financial industry regulations and data protection laws.

### **d. Data Warehousing**

- **Purpose:**
  - **Analytical Processing:** Support business intelligence and reporting needs by aggregating data from various sources.
- **Azure Data Warehouse:**
  - **Implementation:** Utilize Azure Synapse Analytics to create a scalable data warehouse solution.
  - **Data Integration:** Implement ETL (Extract, Transform, Load) processes to integrate data from PostgreSQL and other sources.
- **Reporting Tools:**
  - **Business Intelligence:** Integrate with tools like Power BI to enable data visualization and advanced analytics for decision-making.
- **Data Governance:**
  - **Quality Assurance:** Ensure data accuracy, consistency, and reliability within the data warehouse.
  - **Security Measures:** Implement role-based access controls and encryption to protect sensitive data in the warehouse.

### **e. Data Security and Compliance**

- **Encryption:**
  - **At Rest:** Encrypt all sensitive data stored in databases and archives using AES-256 encryption.
  - **In Transit:** Utilize TLS/SSL protocols to secure data transmission between frontend, backend, and databases.
- **Access Control:**
  - **Role-Based Access:** Implement strict access controls to ensure only authorized users can access or modify sensitive data.
- **Compliance Standards:**
  - **Regulatory Compliance:** Adhere to GDPR, PCI DSS, and other relevant financial data protection regulations.
- **Audit Trails:**
  - **Logging:** Maintain detailed logs of all data access and modifications for auditing and compliance verification.

### **f. Backup and Recovery**

- **Backup Strategy:**
  - **Regular Backups:** Perform daily backups of the PostgreSQL database to ensure data can be restored in case of failure.
  - **Offsite Storage:** Store backups in multiple geographic locations to protect against regional disasters.
- **Recovery Plan:**
  - **Disaster Recovery:** Develop and maintain a disaster recovery plan to restore services with minimal downtime.
  - **Testing:** Regularly test backup and recovery procedures to ensure reliability and effectiveness.

---

By implementing these data management strategies, the bank account management system will ensure secure, reliable, and compliant handling of all data, supporting both operational efficiency and strategic decision-making.

## **7. Non-functional Requirements**

### A. **Security**
Security is critical for all environments (DEV, UAT, PROD), ensuring data protection and system integrity.

1. **Data Encryption**:
   - **At Rest**: Use **AES-256** encryption for all sensitive data in the Azure Database for PostgreSQL.
   - **In Transit**: Use **TLS 1.2 or higher** to ensure secure data transmission between the frontend, backend, and database.

2. **Access Control**:
   - Implement **Azure RBAC** to restrict access, with multi-factor authentication via **Azure AD** for critical components like the database.

3. **Network Security**:
   - Use **Azure Firewall** and **Network Security Groups (NSGs)** to control network traffic, ensuring only trusted IP addresses can access the application.

4. **GitHub Secrets**:
   - Store sensitive data securely using **GitHub Secrets** to prevent unauthorized access during deployments.

5. **Automated Security Scanning**:
   - Utilize **Azure Security Center** to monitor vulnerabilities across DEV, UAT, and PROD environments.

---

### B. **Availability and Reliability**
Ensuring the application is available and reliable minimizes downtime and maximizes efficiency.

1. **Service Level Agreements (SLA)**:
   - Aim for **99.9% availability** for the application, ensuring minimal downtime.

2. **Availability Zones**:
   - Deploy across multiple **Azure Availability Zones** for redundancy and resilience.

3. **Uptime Monitoring**:
   - Connect the DEV environment to **Azure Log Stream** for real-time monitoring. UAT monitoring will be set up after permissions are granted.

4. **Redundant Backups**:
   - Set up **automatic backups** for databases and configuration files across all environments.

5. **Auto-scaling**:
   - Use **Azure App Service Autoscale** to automatically adjust resources based on user demand.

---

### C. **Recoverability**
The system should recover quickly with minimal data loss in case of a failure or disaster.

1. **Point-in-Time Recovery**:
   - Enable **point-in-time recovery** for the Azure Database for PostgreSQL.

2. **Azure Site Recovery**:
   - Set up **Azure Site Recovery** to replicate the application to a secondary location.

3. **Disaster Recovery Plan**:
   - Define an **RTO of 30 minutes** and an **RPO of 15 minutes** for key business operations.

4. **Backup Testing**:
   - Regularly test backups and recovery processes in UAT and PROD environments.

5. **Automated Failover**:
   - Configure **Azure Database for PostgreSQL Flexible Server** for automatic failover in the event of a failure.

---

### D. **Business Continuity**
Maintain critical functions during outages or disasters.

1. **Critical Operations Maintenance**:
   - Use **Azure Traffic Manager** to ensure core operations remain functional during disasters.

2. **Communication Plan**:
   - Use **Azure Monitor** to alert stakeholders during incidents, and establish a communication channel for recovery coordination.

3. **RTO and RPO Compliance**:
   - Set an **RTO of 30 minutes** and an **RPO of 15 minutes** to minimize downtime.

4. **Periodic Drills**:
   - Conduct quarterly drills to simulate disaster scenarios and ensure the recovery plan works as expected.

5. **Minimal Customer Impact**:
   - Ensure minimal frontend disruptions during a disaster to maintain customer trust.

---

### E. **Cost Management**
Optimize resource usage and minimize unnecessary expenses.

1. **Cost Monitoring**:
   - Use **Azure Cost Management and Billing** for real-time cost tracking across all environments.

2. **Autoscaling**:
   - Implement **Azure Autoscale** to dynamically adjust resources during peak and low traffic periods.

3. **Cost Alerts**:
   - Set thresholds with **Azure Alerts** to notify the team of unexpected spending spikes.

4. **Reserved Instances**:
   - Use **Azure Reserved Instances** for long-term workloads to save costs.

5. **Resource Tagging**:
   - Tag resources for more granular cost tracking and management.

---

### F. **System Maintenance and Support**
Maintain system performance with minimal downtime.

1. **Version Control**:
   - Use **GitHub** for version control, ensuring all changes are documented and reversible.

2. **Patch Management**:
   - Apply regular patches via **Azure Update Management**, testing them in DEV and UAT before PROD deployment.

3. **Automated Monitoring**:
   - Utilize **Azure Monitor** and **Application Insights** for system health monitoring and automated alerts.

4. **Incident Management**:
   - Use **Azure Service Health** to notify the team of incidents and guide resolution steps.

5. **User Support**:
   - Provide user-facing documentation and self-service tools like FAQs for troubleshooting common issues.

## **8. Software Modelling**

### **A. Use Case and Sequential Model**

### **A. Accessing the Homepage**

1. **Use Case**: Accessing the IE Bank System Homepage
   - **Actors**: Bank Users
   - **Precondition**: User opens the IE Bank system in a web browser.
   - **Main Flow**:
     1. The user accesses the homepage.
     2. The user is presented with two options:
        - **Skull Component**: Displays database information on the website.
        - **Accounts Component**: Retrieves user information via API and displays all users in the database.
   - **Post_condition**: The user remains on the homepage, ready to proceed with their banking activities.

2. **Sequential Flow**:
   - **Step 1**: User opens the homepage.
   - **Step 2**: User selects either the Skull or Accounts component.
   - **Step 3**: Depending on the selection:
     - **Skull Component**: System loads database information onto the homepage.
     - **Accounts Component**: System fetches user data via API and displays it.
   - **Step 4**: The homepage updates based on the selected component.

### Notes
- The system ensures that the user is always returned to the homepage, regardless of their choice.

![Homepage Screenshot](./images/Page1.png)

### **B. Accessing the Account**

![Account Screenshot](./images/account.png)

### **C. Adding a New Account**

#### Description:
Users can add a new account using a simple and intuitive process. The action takes place on the accounts page, where users interact with the "Add Account" component.

#### Steps:

1. **Initiate Action**: The user clicks the "Add Account" button on the accounts page.
2. **Form Display**: A form appears, prompting the user to input the required account details.
3. **Submit Request**: Once the form is completed, the frontend sends an API request to the backend to create the new account.
4. **Backend Processing**: The backend processes the request and, upon success, generates a confirmation code.
5. **Update UI**: The frontend fetches an updated list of all user accounts and displays it to the user.

#### Post_condition:
The new account is successfully created and displayed in the user's account list.

![Homepage Screenshot](./images/Page2.png)

![Homepage Screenshot](./images/submit.png)

### **D. Edit Account Name**

#### Description:
Users can easily modify the name of an existing account through a simple process.

#### Steps:
1. **Initiate Action**: The user selects the "Edit" button for the account they wish to update.
2. **Form Display**: A form appears, prompting the user to input the new account name.
3. **Validation**: The system validates the provided name to ensure it meets the required criteria.
4. **Submit Request**: Once validated, the frontend sends an API request to the backend to update the account name.
5. **Backend Processing**: The backend processes the request and updates the account name in the system.

#### Postcondition:
The account's name is successfully updated and reflected in the system.

![Homepage Screenshot](./images/Page3.png)

* Editing Name to Aswin

![Homepage Screenshot](./images/create.png)


* After editing ->

![Homepage Screenshot](./images/submit_2.png)

### **E. Delete Account**

#### Description:
Users can delete an existing account through a straightforward process.

#### Steps:
1. **Initiate Action**: The user clicks the "Delete" button associated with the account they wish to remove.
2. **Account Deletion**: The frontend removes the account from the table and sends a delete request to the backend.
3. **Backend Processing**: The backend processes the request and deletes the account via its API.

#### Post_condition:
The account is successfully deleted and no longer appears in the user's account list.

* Before Deleting ->

![Homepage Screenshot](./images/submit_2.png)

* After deleting ->

![Homepage Screenshot](./images/after_delete.png)

### **F. Class Model: Account**

#### Description:
The **Account** class is the primary class in the application and contains six key attributes.

#### Attributes:
1. **Account ID**: Unique identifier for each account.
2. **Account Name**: The name associated with the account.
3. **Account Balance**: The current balance in the account.
4. **Currency**: The currency type for the account balance.
5. **Country**: The country associated with the account.
6. **Creation Date**: The date when the account was created.

* Class Model ->

![Homepage Screenshot](./images/Page4.png)

* Models Description -> 

![Homepage Screenshot](./images/MODELS.png)

### **B. Entity Relationship Diagram**

![Homepage Screenshot](./images/ER.png)

### **C. Data Flow Diagram**

![Homepage Screenshot](./images/DD.png)

<br/>

## 9. Design

### A. **Infrastructure Architecture Design**

![Homepage Screenshot](./images/infra_Aswin.png)

###  B. **GUI Mockups**

* Home Page --> 

![Homepage Screenshot](./images/gui_2.png)

* Accounts Page Mockup --> 

![Homepage Screenshot](./images/GUI.png)

### C. **Release Strategy**

The release process involves deploying code and infrastructure components in multiple stages to ensure stability and quality. The **GitHub flow strategy** will be adopted to ensure code reviews are performed before merging. The release proceeds in the following sequence:

1. **Local Development Environment**: Initial implementation and testing of new features.
2. **Cloud Development Environment**: Collaborative development and integration testing on Azure.
3. **User Acceptance Testing (UAT) Environment**: Final validation by business analysts to ensure the application is ready for production release.

Deployment is automated using **Azure**, which ensures consistent delivery across all environments, enabling smooth transitions between stages.

### D. **Environment Design**

#### 1. Local Development Environment
- **Purpose**: Implement new features and fix bugs.
- **Components**:
  - **Local Server**: Hosts the application locally for testing during development.
  - **Code Editor**: Allows developers to write and edit code.
  - **Version Control System**: Manages source code changes and collaboration (e.g., Git).

#### 2. Cloud Development Environment
- **Purpose**: Facilitate collaboration and integration testing among developers.
- **Hosting**: Deployed on **Azure** to enable shared access for distributed teams.

#### 3. User Acceptance Testing (UAT) Environment
- **Purpose**: Validate the application by business analysts before production release.
- **Configuration**: Designed to mimic the **Production Environment** to ensure reliable testing and validation.

### E. **Git Workflow Strategy**

In our project, we adhere to a Git Feature Branch workflow that ensures a smooth and structured process for deploying code changes to both the **Development** and **User Acceptance Testing (UAT)** environments. The following configurations and conditions are implemented to meet this workflow strategy.

### Branch Protection and Pull Request Rules

#### 1. Branch Protection:
- The **main** branch is protected across all repositories (Frontend, Backend, and Infrastructure) to prevent direct commits.
- All changes must be made via pull requests (PRs) that require approval before merging.

#### 2. Pull Request Workflow:
- The **main** branch is configured to require PRs for all modifications.
- The rule ensures that no direct changes are made to the main branch without proper review.

### Workflow Conditions

We have configured GitHub workflows with the following strategies:

- **Development Environment**:
  - Any branch can trigger automatic deployment to the Development environment upon every code commit.
  - This ensures continuous integration and testing in the development phase without impacting the main production branch.

- **User Acceptance Testing (UAT) Environment**:
  - UAT is configured to be triggered **only** when a pull request is made to the main branch.
  - This ensures that only validated changes are tested in the UAT environment, mimicking a near-production setup.

### GitHub Workflow Configurations

Our workflows across **Frontend**, **Backend**, and **Infrastructure** repositories are identical and follow these principles:

#### 1. Development Workflow:

- Triggered on any commit to any branch **except** the `main` branch.
- **Actions**:
  - Build the code.
  - Deploy to the Development environment.

```yaml
on: [push]
branches-ignore:
  - main
jobs:
  - build
  - deploy-development
```

#### 2. UAT Workflow:

- Triggered on any pull request (PR) to the main branch.
- **Actions:**
  - Build the code.
  - Deploy to the UAT environment.

```yaml
on: [pull_request]
branches:
  - main
jobs:
  - build
  - deploy-uat
```

#### 3. Manual Triggering:

- Both workflows support manual triggering, allowing for flexibility during deployment and testing.
- This can be initiated via the GitHub UI, enabling additional control when necessary.

#### 4. UAT Environment Capacity Setup

For the UAT environment, we use the following Azure resources:

Azure PostgreSQL Flexible Server:

* Tier: Burstable

* SKU: Standard_B1ms (1 vCore, 2 GiB memory, 640 max IOPS)

**Azure App Service Plan for Linux:**

Plan: Basic Service Plan

SKU: B1 (1 vCore, 1.75 GiB memory)

- This setup provides adequate resources to mirror a production environment while maintaining cost efficiency during the testing phase. The setup supports necessary capacity for testing with realistic user loads and database interactions.


Github Workflow Directory: [ie-bank-be/workflow](https://github.com/smaswin21/Banking_Infra/tree/main/.github/workflows)


## 10. **Software Quality Assurance (SQA) Requirements**

Software Quality Assurance (SQA) ensures that the IE Bank Account Management System adheres to the following quality standards:

- **Functional and Unit Testing**: Comprehensive unit tests for the `Account` model and functional tests for the API endpoints.
  
- **Continuous Improvement**: Automated test suites are continuously maintained to adapt to new features and requirements.
  
- **Security Testing**: Periodic testing of security measures to ensure protection against vulnerabilities.
  
- **Performance Testing**: Regular performance tests to ensure the system can handle expected loads.

By following these SQA requirements, we ensure that the system is reliable, secure, and performs as expected in production environments.

### A. **Testing Strategy**

### 1. Testing Approach

Our testing approach for the **IE Bank Account Management System** includes multiple layers to ensure comprehensive coverage:

- **Unit Testing**: 
  - We utilize `pytest` to test individual components, particularly the `Account` model, in isolation.
  
- **Functional Testing**: 
  - Automated tests verify the correct operation of API endpoints and their responses.
  
- **Integration Testing**: 
  - We test the interaction between system components, such as the API and the database.
  
- **User Acceptance Testing (UAT)**: 
  - Real users interact with the system in a production-like environment to validate usability and functionality.

### 2.  Major Testing Activities

- **Automated Test Suites**: 
  - Develop and maintain automated test suites to ensure continuous testing coverage.
  
- **Continuous Integration (CI) Testing**: 
  - Run automated tests on each code push using GitHub Actions.

- **Manual Testing**: 
  - Regular manual testing sessions are conducted for exploratory and edge case testing.
  
- **Security and Performance Testing**: 
  - Perform periodic security and performance tests to ensure reliability and protection against vulnerabilities.

### 3. Testing Tools

- **pytest**: 
  - Used for unit and functional testing of individual components and API endpoints.
  
- **GitHub Actions**: 
  - Facilitates continuous integration, automating test runs on each code change.
  
- **Postman**: 
  - Used for API testing and documentation, ensuring the API works as expected.


### **Functional Tests**

#### Test Cases

1. **Retrieve All Accounts**
   - **Endpoint:** `GET /accounts`
   - **Description:** Fetches a list of all bank accounts.
   - **Expected Outcome:** HTTP status code `200 OK`.

2. **Access Invalid Route**
   - **Endpoint:** `GET /wrong_path`
   - **Description:** Attempts to access a non-existent route.
   - **Expected Outcome:** HTTP status code `404 Not Found`.

3. **Create a New Account**
   - **Endpoint:** `POST /accounts`
   - **Description:** Creates a new bank account with specified details.
   - **Payload:** 
     ```json
     {
       "name": "John Doe",
       "currency": "€",
       "country": "Spain"
     }
     ```
   - **Expected Outcome:** HTTP status code `200 OK`.

4. **Update an Existing Account**
   - **Endpoint:** `PUT /accounts/1`
   - **Description:** Updates the name of the account with ID `1`.
   - **Payload:** 
     ```json
     {
       "name": "Dev-Aswin"
     }
     ```
   - **Expected Outcome:** HTTP status code `200 OK`.

5. **Delete an Account**
   - **Endpoint:** `DELETE /accounts/1`
   - **Description:** Deletes the account with ID `1`.
   - **Expected Outcome:** HTTP status code `200 OK`.

6. **Retrieve Account by ID**
   - **Endpoint:** `GET /accounts/1`
   - **Description:** Fetches details of the account with ID `1`.
   - **Expected Outcome:** HTTP status code `200 OK`.

### Functional Test Implementation

```python
from iebank_api import app
import pytest

def test_get_accounts(testing_client):
    response = testing_client.get('/accounts')
    assert response.status_code == 200

def test_dummy_wrong_path():
    with app.test_client() as client:
        response = client.get('/wrong_path')
        assert response.status_code == 404

def test_create_account(testing_client):
    response = testing_client.post('/accounts', json={'name': 'John Doe', 'currency': '€', 'country' : 'Spain'})
    assert response.status_code == 200

def test_update_account(testing_client):
    testing_client.post(
        "/accounts", json={"name": "John Doe", "country": "Spain", "currency": "€"}
    )  
    response = testing_client.put("/accounts/1", json={"name": "Dev-Aswin"})
    assert response.status_code == 200

def test_delete_account(testing_client):
    response = testing_client.post(
        "/accounts", json={"name": "John Doe", "country": "Spain", "currency": "€"}
    )
    response = testing_client.delete("/accounts/1")
    assert response.status_code == 200

def test_get_account_by_id(testing_client):
    response = testing_client.post(
        "/accounts", json={"name": "John Doe", "country": "Spain", "currency": "€"}
    )
    response = testing_client.get("/accounts/1")
    assert response.status_code == 200
```

### **Unit Tests**

### Test Cases

#### 1. **Create Account**

- **Description**: Verifies that a new Account instance initializes with correct attributes.
- **Assertions**:
  - `name` is correctly set.
  - `currency` is correctly set.
  - `country` is correctly set.
  - `account_number` is generated and not `None`.
  - `balance` is initialized to `0.0`.
  - `status` is set to `'Active'`.

---

#### 2. **Deactivate Account**

- **Description**: Tests the deactivation method of the Account model.
- **Assertions**:
  - `status` is updated to `'Inactive'`.

---

#### 3. **Update Account Status**

- **Description**: Ensures that updating the status attribute works correctly.
- **Assertions**:
  - `status` is correctly updated to `'Inactive'`.

---

```python
from iebank_api.models import Account
import pytest

def test_create_account():
    account = Account('John Doe', '€', "Spain")
    assert account.name == 'John Doe'
    assert account.currency == '€'
    assert account.country == "Spain"
    assert account.account_number is not None
    assert account.balance == 0.0
    assert account.status == 'Active'

def test_deactivate_account():
    account = Account('John Doe', '€', "Spain")
    account.__deactivate__()
    assert account.status == 'Inactive'

def test_update_account_status():
    account = Account('John Doe', '€', "Spain")
    account.status = 'Inactive'
    assert account.status == 'Inactive'
```

**GitHub Directory**

The tests are organized within the backend repository as follows:

Backend Tests Directory: [ie-bank-be/tests](https://github.com/smaswin21/Back-End-IE-Bank/tree/main/tests)

### User Acceptance Testing (UAT)

- **Objective**: 
  - Validate usability and ensure the system meets user needs before release.
  
- **Methodology**:
  - Real users will interact with the application in an environment mirroring production.
  - Tasks will include account creation, transactions, and other core functionality tests.

- **Assessment**:
  - Tests will evaluate whether the application meets user expectations.
  - Discrepancies, unexpected behaviors, or missing functionalities will be documented for resolution before deployment.

---
