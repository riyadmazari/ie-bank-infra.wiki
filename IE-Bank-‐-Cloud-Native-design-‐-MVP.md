# **PROJECT OVERVIEW**

## Product Description

IE Bank is a digital banking application designed to provide a seamless and secure banking experience for both administrators and bank users. The application supports fundamental banking operations, user management, and adheres to cloud-native design principles for scalability, reliability, and cost-effectiveness.

## Objectives
The primary objectives of this software project are the following and will be explained in detail in the requirements section:

1. User Management Portal
2. Default Admin User
3. Admin User Authentication
4. Bank User Account Management
5. Restricted Access for Bank Users
6. Money Transfer Functionality

In summary, the IE Bank project goal to revolutionize the banking experience by creating a secure and user-friendly digital application, facilitating banking operations like viewing transactions and managing accounts, with a focus on restricted access to ensure user privacy. To develop this project, Cloud-native design principles are used, utilizing Docker containers for the backend and Azure Static Web Apps for the frontend, with careful consideration of security and reliability aspects. 

The overall aim is to deliver a high-quality product that aligns with customer expectations and follows industry best practices.

***
# **TEAM**

## Performing Organizations and their Responsibilities:

- Product owner - Riyad Mazari: Guides product development by defining the vision, managing the product backlog, and ensuring value delivery to customers and the business through collaboration with the team and stakeholders.

- Cloud architect - Cristina Lorenzo:Specializes in designing and overseeing cloud solutions, ensuring they are scalable, reliable, and cost-effective. They possess deep knowledge in cloud technologies, architecture, security, and best practices.

- Cloud full stack developer - Sofía Moreno and Francisco Magot: Possesses expertise in both front-end and back-end development within cloud environments. They utilize various cloud services and technologies to build comprehensive cloud applications that meet business and user requirements.

- Cloud infrastructure developer - Yong Woon Hao and Rama Siva Sarwari Mallela: Focuses on creating cloud infrastructure with the aid of technologies like Infrastructure as Code (IaC), enhancing speed, consistency, scalability, reliability, and security in cloud solutions.

- Cloud security developer - Ana Sauras and Katherine Duque: Merges cloud computing with cybersecurity to forge secure cloud solutions. They're versed in cloud security principles, policies, and practices, and work across different cloud platforms to safeguard organizational data and assets.

- Site reliability engineer - Alejandro Gutierrez: Implements software engineering methods to IT operations tasks to enhance the reliability, efficiency, and scalability of software services. SREs utilize tools and practices to monitor, troubleshoot, and automate system operations.

## Technical Management and Control

- Management Approach: A detailed project plan will be created, outlining the timeline, milestones, and cost estimates, following a Scrum approach, with a product owner defining the backlog, architects making initial design decisions promptly, and regular sprint planning sessions to ensure adherence to the parameters defined and be able to meet the project deadline, December 10th.

- Project Approach: The project will follow the GitHub Flow, with version control, code review, and pull request-based development. This will ensure collaboration, code quality, and progress tracking. Furthermore, it will implement agile principles, facilitating adaptability to changing requirements and encouraging regular communication between team members; and it will follow a Test-Driven Development (TDD) approach, with acceptance criteria documented in user stories and translated into tests.

- Team Approach: The team will adhere to industry standards and best practices in software development, ensuring code quality, security, and maintainability. Unit and functional testing will be integral to the development process.

- Tasks:
  1. Requirements Analysis and Refinement
  2. Technical Debt Assessment and Refactoring
  3. Homepage Design and Implementation
  4. Account Creation Feature Development
  5. Unit and Functional Testing
  6. Integration with IE Bank API
  7. Deployment of User Acceptance Testing (UAT) Environment

In summary, the project employs agile practices, feature branching, and automated testing to manage and control technical aspects, ensuring adherence to the Scrum framework and promoting a systematic approach to development, testing, and deployment. 

***
# **CONSTRAINTS**

- Standards Imposed on the Solution:
The application is required to be deployed on Microsoft's Azure cloud platform. Furthermore, the project will use GitHub for version control, and GitHub Actions for continuous integration and continuous deployment.

- Schedule:
The project deadline is set for December 10th, 2023, at 11:59 pm. This requires good time management on all phases of development, from initial planning to final deployment, including testing and documentation.

- Budget:
The project's financial plan is indirectly constrained by the Azure service tier that will be provided by Alvaro Guadamillas, the course instructor. This service tier is expected to have some restrictions on computational resources, storage capacity, and data transfer capabilities, which will have an effect on the application's design and scalability of the application.

- Preferred Software Programming Languages and Frameworks:
  * Vue.js will be used for building the frontend, focusing on the user interface and user experience.
  * Python, specifically the Flask framework, will be employed for backend development to handle API requests and business logic.
  * PostgreSQL will serve as the relational database management system for storing persistent data.

- Required Development Tools:
  * Vue CLI will be the toolchain for frontend development, providing a development server and build tools.
  * Flask will be used as the web framework for building the backend API.
  * GitHub will serve as the version control system, facilitating code reviews and team collaboration.
  * GitHub Actions will be used for automating testing and deployment tasks.
  * Azure will be the cloud platform for hosting the application and database.

- Handling of Security Requirements:
  * User Authentication: Basic username and password authentication is implemented for both admin and bank users.
  * Admin Access Control: Admin users have exclusive access to the users management portal, ensuring restricted privileges.
  * GitHub Security: DevOps practices include branch protection policies on GitHub, enforcing code review and approval mechanisms to enhance the security of the codebase.

- Potential Risks:
Specific risks have not been identified, nevertheless, there is a potential risk of exceeding the resource limitations given by the Azure service tier, which could reduce the application performance.

***
# **GENERAL SYSTEM DESCRIPTION**

## System Context

The IE Bank App MVP is designed to provide a modern and secure digital banking experience for users. It encompasses two main components: the Backend, responsible for user and account management, and the Frontend, offering a simplified interface for users to interact with their accounts.

<img width="1311" alt="image" src="https://github.com/riyadmazari/ie-bank-infra/assets/118300849/87666342-e350-474a-abe5-d4b6a1afca34">

## System Environments and Modes

- Backend Services:
  * User Management Service: Handles admin user operations, such as viewing, creating, updating, deleting bank users, and making transactions.
  * Authentication Service: Manages user authentication, allowing admin and bank users to log in securely.
  * Account Management Service: Enables bank users to perform various banking operations, including viewing accounts, transactions, and transferring money.

- Frontend: 
The frontend is a static web app that provides a simple and intuitive user interface. It interacts with the backend services through secure APIs to fetch and display user-specific information.

- Database:
A relational database is used to store user information, account details, and transaction records. The database ensures data consistency and integrity across services. It´s accessed via SQL queries from the Flask backend.

- Azure Cloud Platform:
Docker containers are organized using Azure App Service for Containers, providing scalability, flexibility, and ease of deployment. This allows for efficient resource utilization and simplified management. They are managed through Azure's web portal, CLI, and Bicep language for IaC.

-  Integration Points:
The backend services communicate with each other through secure APIs. The frontend communicates with the backend via HTTPS to ensure data privacy and integrity. Integration points are secured using appropriate authentication mechanisms.

- Scalability and Performance:
The system is designed to be scalable, allowing for the addition of resources as the user base grows. This monitoring tools ensure optimal performance under varying workloads.

## User Characteristics

- Admin Users:
  * Roles and Responsibilities:
     - Admin users have the responsibility of managing other bank users.
     - They can view, create, update, and delete bank users.
     - Admin users have full access to the users management portal.
  
  * Authentication:
     - Admin users log in using a username and password.
     - Default admin user credentials are created upon the initial launch.

- Bank Users:
  * Roles and Responsibilities:
     - Bank users are customers of the account management portal.
     - They can have one or more bank accounts associated with their profile.
     - Bank users can perform various banking operations through the account management portal.
  
  * Authentication:
     - Bank users log in using a username and password.
     - They can view only their own bank accounts and transactions.

  * Money Transfer:
     - Bank users can transfer money to other existing accounts within the bank.

Admin users focus on user management, while bank users engage in account-related activities.

## Operational Scenarios

| **Scenario**                               | **User Type**  | **Objective**                                                                                     | **Steps**                                                                                                              |
|--------------------------------------------|----------------|---------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| Admin User Management                     | Admin          | Manage bank users through the users management portal.                                            | 1. Log in to the IE Bank App using admin credentials. 2. Navigate to the users management portal. 3. View, create, update, and delete bank users as needed.                              |
| Admin Login                               | Admin          | Log in securely to access the admin features.                                                      | 1. Open the IE Bank App. 2. Enter the admin username and password. 3. Successfully log in to access the users management portal.                                                     |
| Bank User Account Operations               | Bank User      | Perform various operations related to their accounts.                                               | 1. Log in to the IE Bank App using bank user credentials. 2. View their own bank accounts. 3. Access account details and transactions. 4. Initiate a money transfer to another account.   |
| Bank User Login                           | Bank User      | Log in securely to access their account information.                                                | 1. Open the IE Bank App. 2. Enter the bank user username and password. 3. Successfully log in to access their personalized account portal.                                            |
| Money Transfer                            | Bank User      | Transfer money to another existing account within the bank.                                       | 1. Log in to the IE Bank App using bank user credentials. 2. Select the option to transfer money. 3. Enter recipient's account number and transfer amount. 4. Confirm the transaction. |


## Environments Design

### Environments:

1. **Development Environment:**
   - **Purpose:** Development and testing of new features.
   - **Components:**
     - Frontend (Static Web App)
     - Backend Server (Docker Container)
     - Database
   - **Deployment Process:**
     - Feature branches trigger automatic deployment.
     - Developers test new features in this environment.

2. **User Acceptance Testing (UAT) Environment:**
   - **Purpose:** Validation of features and user acceptance testing.
   - **Components:**
     - Frontend (Static Web App)
     - Backend Server (Docker Container)
     - Database
   - **Deployment Process:**
     - Pull requests to the main branch trigger automatic deployment.
     - Stakeholders and users test and validate features.

3. **Production Environment:**
   - **Purpose:** Live deployment for end-users.
   - **Components:**
     - Frontend (Static Web App)
     - Backend Server (Docker Container)
     - Database
   - **Deployment Process:**
     - Pushes to the main branch trigger automatic deployment.
     - Only stable and validated features are deployed.

### Infrastructure Services:

1. **Azure Services:**
   - Utilized for cloud-native deployment.
   - App Service for hosting Docker containers.
   - Additional services for scalability, security, and monitoring.

2. **GitHub Actions:**
   - CI/CD pipelines for automating testing and deployment.
   - Workflow triggers based on branch pushes and pull requests.

### Deployment Workflow:

1. **Feature Branch Deployment:**
   - Triggered by pushes to feature branches in the GitHub repository.
   - Deploys to the development environment for testing new features.

2. **Pull Request Deployment:**
   - Triggered by pull requests to the main branch in the GitHub repository.
   - Deploys to the UAT environment for user acceptance testing.

3. **Main Branch Deployment:**
   - Triggered by pushes to the main branch in the GitHub repository.
   - Deploys to both the UAT and production environments.

### Summary:

The environments are structured to support development, testing, and production phases. Azure services provide the cloud infrastructure, GitHub Actions automate the CI/CD processes, and the deployment workflow ensures a controlled and validated release of features to different environments. This design supports continuous integration, testing, and delivery while maintaining separation between development and production environments.

***
# **FUNCTIONAL REQUIREMENTS**

1. User Management Portal: The web application should include a users management portal that can be accessed and controlled by an Admin user. The portal should allow an admin user to view, create, update and delete bank users.

2. Default Admin User: The web application should automatically create an admin user with a default admin username and password when it is first launched. The admin user should have full access to the users management portal.

3. Admin User Authentication: Admin users should be able to log in to the web application using their username and password, and get access to the users management portal.

4. Bank User Account Management: Bank users can have one or more bank accounts associated with their user profile, and they can use the account management portal to perform various banking operations.

5. Restricted Access for Bank Users: Bank users should be able to log in to the web application using their username and password, and view only their own bank accounts and transactions.

6. Money Transfer Functionality: Bank users should be able to transfer money to other existing accounts in the bank from the account management portal, by entering the recipient’s account number and the amount to be transferred.

- Log in page:
![log in page](https://github.com/riyadmazari/ie-bank-infra/assets/118300849/e6ede9b6-91ad-479b-9811-c7efe9f761ee)

- Admin menu page
![admin menu page](https://github.com/riyadmazari/ie-bank-infra/assets/118300849/4baef018-2782-4804-a040-02c11f2f0cfd)

- Users menu page
![users menu page](https://github.com/riyadmazari/ie-bank-infra/assets/118300849/abebd3bd-fb31-4de5-ade4-a213394a4509)

- Admin account management portal
![account management portal del admin](https://github.com/riyadmazari/ie-bank-infra/assets/118300849/3c367e2e-29c3-47b5-aeda-7a8eaf9e5c49)

- Admin users management portal
![ users management portal del admin](https://github.com/riyadmazari/ie-bank-infra/assets/118300849/e6ec99ab-21fc-4b72-b14d-6a7378a2897e)

- User account management portal
![ account management portal del bank user](https://github.com/riyadmazari/ie-bank-infra/assets/118300849/7dac10bf-d378-4156-94be-1a38540b1ec6)

***
# **INTERFACE REQUIREMENTS**

## Backend interface requirements:

- The backend component should expose well-defined API endpoints as specified in 'routes.py' to allow communication with the frontend.
- The API endpoints should follow RESTful principles or any other defined conventions.
- The backend should provide a reliable connection to the database, as defined in 'models.py,' to ensure data integrity and availability.
- Integration with the frontend should be seamless, with 'Skull.vue' handling backend connection, API calls, and data retrieval.
- The 'requirements.txt' file should specify the necessary Python packages and dependencies for the backend, ensuring compatibility and reliability.

## Frontend Interface Requirements:

- The frontend should interact with the backend through API calls to retrieve and display account-related information and other relevant data.
- Vue.js components, such as 'AppAccounts.vue' and 'HomePage.vue,' should communicate effectively with each other and with the backend.
- The frontend should be configured to use different environment-specific settings as specified in '.env.development' and '.env.uat' files for development and UAT environments.
- Inside the Accounts page, users are able to navigate the different accounts already created; users are able to create a new accounts entering the information in the input fields; users can view their account balance, account status, account ID; users are able to edit and delete respectively their desired account and make transactions.

## Infrastructure Interface Requirements:

- The infrastructure component should provision and configure Azure resources as specified in 'ie-bank-infra.yml.'
- Azure resources, such as App Service instances and databases, should be provisioned with the configurations defined in 'app-service.bicep' and parameter files.
- The infrastructure should support the deployment of the backend and frontend components, ensuring they have the necessary connectivity and resources.

***
# **NON-FUNCTIONAL REQUIREMENTS/ OPERATIONAL REQUIREMENTS**




***
# **SOFTWARE MODELING**

## Use Case and Sequential model

## Class model

***
# **SQA REQUIREMENTS**

## Quality Plan

## Test Plan

## Testing Schedule

## Documentation Plan

## Delivery, Installation, and Acceptance

***
# **APPENDICES**
