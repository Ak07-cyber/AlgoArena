### Overview


The purpose of this document is to provide an overview of the project, its objectives, and the key components involved. so basically i want to enhance my coding and system architecture skills. and i this project i want to build something like leetcode clone. The project will focus on creating a platform where users can practice coding problems, submit solutions, the main feature would be understanding the complex db schema and implementing it in a way that is efficient and scalable. The project will also include user authentication, problem categorization, and a leaderboard to track user progress.

the backend will be built using the expressjs and for the database we will use prisma as an ORM to interact with the database(postgreSQL). The frontend will be developed using next.js , providing a responsive and user-friendly interface for users to interact with the platform.

for the messaging queue we will use redis to handle asynchronous tasks such as sending notifications and processing user submissions. This will help in improving the performance and scalability of the application.

this would help me in understanding the end-to-end development process, from designing the database schema to implementing the backend and frontend components. Additionally, it will provide hands-on experience with various technologies and frameworks, enhancing my coding and system architecture skills.

the workers will be responsible for processing user submissions, running code in a secure environment, and returning the results to the users. This will involve setting up a sandboxed environment to execute user code safely and efficiently.

for the workers we will use docker to create isolated environments for executing user code. This will ensure that the code runs securely without affecting the main application or other users' submissions.

for workers we will use golang to implement the logic for processing user submissions and executing code in the sandboxed environment. Golang's performance and concurrency features make it a suitable choice for handling multiple user submissions simultaneously. or we ccan use nodejs for the workers as well, depending on the requirements and performance considerations.

i need assistance in designing the database schema, implementing the backend and frontend components, setting up the messaging queue, and configuring the workers for processing user submissions. Additionally, I would like guidance on best practices for code organization, testing, and deployment to ensure a robust and maintainable application.

i dont want to one the entire application this wont help me in understanding the end-to-end development process. Instead, I want to focus on specific components of the application, such as designing the database schema, implementing the backend and frontend components, setting up the messaging queue, and configuring the workers for processing user submissions. By working on these individual components, I can gain a deeper understanding of each aspect of the application and how they interact with each other.

i want ai assisted developement and not ai writing the entire code for me. i want to understand the logic behind the code and the architecture of the system.

***your Job:***
-provide me the architecture and design of the system.
-Provide me the database schema and the relationships between different entities.
-Guide me through the implementation of the backend and frontend components.
-Assist in setting up the messaging queue and configuring the workers for processing user submissions.
-Provide best practices for code organization, testing, and deployment to ensure a robust and maintainable application.
-the file structure of the project and how to organize the codebase for better maintainability and scalability.
-what would be better a microservide architecture or a monolithic architecture for this project, and the pros and cons of each approach.

-- i want you to create a plan and roadmap for the project in a folder named docs the file structure the project developement structure which thing i should build first and what should be built later, and the technologies that will be used for each component. The roadmap should include milestones and timelines for each phase of the project, ensuring a structured approach to development.

- i am gonna do manual coding and not using any ai code generation tools. i want to understand the logic behind the code and the architecture of the system. i want you to provide me with guidance, explanations, and best practices throughout the development process.

-the guidance i say is like first setup the repo the folder structure the db and prisma setup , routes the crud , then the frontedn then the queue setup the workers and how to create a sandboxed environment for executing user code, and finally the deployment process. I want to understand each step and the reasoning behind it, so I can learn and improve my coding and system architecture skills.