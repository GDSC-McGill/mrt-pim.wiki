## Introduction 🥇 

![image](https://github.com/GDSC-McGill/mrt-pim/assets/45018625/6e3d5ca0-02f3-497c-a4cf-a900068684ce)

Welcome to the mrt-pim wiki! This project is the first of many projects
in collaboration with other McGill University Clubs. In this case, we will
be working hand in hand with the [MRT](https://www.mcgillrocketteam.com/) (McGill Rocket Team 🚀) club to create an
inventory manager for all their printed circuit board's components 🖱️  .

The GDSC Executive team would also like to express our appreciation and gratitude
to whoever is willing to dedicate hours of their free time towards building this project.
It will be a great learning experience for everyone involved and it will give a chance for
people with no real world experience to see what it is like to work in a team of developers
on a real world application!💥  

## What are we developing?

The primary goal of this project is to develop a comprehensive inventory management application tailored specifically for the McGill rocket team. This application is designed to streamline the management of their boards and components, enabling efficient tracking and organization of inventory. By integrating features such as receipt scanning and a versioning system, the application will provide a clear record of inventory changes, including who made specific modifications to which board. Additionally, the ability to log in and view these changes will enhance accountability and transparency within the team. Overall, this application aims to optimize the inventory management process for the McGill rocket team, facilitating smoother operations and better project outcomes.

## How are we developing this? 🛠️ 

To develop the inventory management web application for the McGill rocket team, we are utilizing a modern technology stack and following best practices to ensure a robust and user-friendly application.

### Technology Stack 💻 

- **Frontend and Backend**: We are using **[Next.js](https://nextjs.org/docs)**, a React framework that combines server-side and client-side rendering techniques, to build both the frontend and backend of our application. This allows for a seamless full-stack development experience.
- **Database**: For our database, we are using **[PostgreSQL](https://www.postgresql.org/docs/)**, a powerful open-source relational database that offers reliability, performance, and advanced features.
- **ORM**: To interact with the database, we are using **[Prisma ORM](https://www.prisma.io/docs/)**. Prisma provides a type-safe and easy-to-use interface for querying and manipulating data in TypeScript.
- **Authentication**: For handling user authentication, we are integrating **[NextAuth.js](https://next-auth.js.org/getting-started/introduction)**, which simplifies building secure authentication flows in Next.js applications.
- **UI Components**: For the user interface, we are leveraging **[shadcn/ui](https://ui.shadcn.com/docs)**, a React component library that provides a set of pre-designed components for building beautiful and responsive interfaces.

### Development Approach 👷🏽 

- **TypeScript**: The entire application is being developed in **[TypeScript](https://www.typescriptlang.org/docs/)**, ensuring type safety and better developer experience.
- **Version Control**: We are using **[Git](https://git-scm.com/doc)** for version control, with the codebase hosted on **[GitHub](https://docs.github.com/en)**. This allows for collaborative development and easy tracking of changes.
- **Workflow**: We will use a subset/flavour of Gitflow development workflow.
- **Code Reviews**: All code changes are subject to peer review before merging, ensuring code quality and consistency.
- **Continuous Integration/Continuous Deployment (CI/CD)**: We are implementing CI/CD pipelines to automate testing and deployment, enabling faster and more reliable releases.
