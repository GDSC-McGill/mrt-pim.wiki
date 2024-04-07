## Welcome to the contribution guide

Welcome to the contribution guide, make sure to read all of the sections to first understand the idea behind the code and also to understand the code structure of the application. This will ensure a great understanding of the app and will ease you into contributing to the application. 

## Picking issues 🧭 

The project is divided in **Milestones** as can be seen on the issues tab. Visit and look for issues that interest you. You can either decide to focus on a milestone and pick tasks specific to it or you can try to diversify and pick an issue from everywhere. If you have ideas for features or extra issues, make sure to contact one of the codeowners (who are in the `CODEOWNERS` file).

🔴 some important notes:
1. Make sure to look at dependant issues before start one ⚠️ 
2. Make sure to look at similar code before starting an issue to see how it was done before. Code consistency is very important. 
3. When you're ready to merge your changes, create a pull request and request a review from a codeowner or another team member. Make sure your PR description clearly outlines the changes and links back to the original issue.
4. Make sure to limit the number of commits (ideally one meaningful commit) and follow [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)

![image](https://github.com/GDSC-McGill/mrt-pim/assets/45018625/0826dd42-ab3a-4e90-b9c6-4b73a29b8788)


## Client Server Architecture 🌲 

In this project, we adhere to a client-server architecture to separate concerns and ensure a modular and scalable application structure. Here's an overview of each component's role in the architecture:

- **`Client (Next.js Frontend):`** The client is responsible for rendering the user interface and handling user interactions. It's built using Next.js, a React framework that enables client-side and server side rendering.

- **`Hooks:`** Hooks are used to encapsulate client side logic, such as data fetching or state management, and provide a way to reuse this logic across different components. Typically, hooks use a React hook in its implementation (like useState).

- **`Server Actions (Controllers):`** Server actions, (in our case) also known as controller methods, are responsible for handling requests from the client. They act as an interface between the client and the services, processing inputs, calling the appropriate service methods, and returning responses to the client. Server actions 'become' http request handlers internally, which serves as a powerful tool for single server web applications.

- **`Services:`** Services contain the business logic of the application. They are responsible for performing operations such as data manipulation, communication with external APIs, and database interactions. Services are called by server actions and provide a way to encapsulate and reuse business logic throughout the application.

## Code Structure :file_folder:

### Prisma
The `prisma` directory is integral to our database operations, containing the schema and seeding mechanisms:

- **`schema.prisma`**: 🗂 This file defines the database schema for PostgreSQL. It includes the data models, their properties, relationships, and the configuration for database connections. 

- **`seed.ts`**: 🌱 This TypeScript script is responsible for populating the database with initial data. 

### Public Folder

The `public` folder in a Next.js project is designated for static files. Anything you put in this folder will be served statically.

### SRC

The src folder is the core of the application. It contains all the code for controllers, configurations, hooks and etc. Here is a detailed explanation for each of these folders:

- **`app`**: This corresponds to the app directory as documented on the NextJs documentation page. Its structure is explained in detail over there so please, take the time to read up. 📖 

- **`components`**: The components folder contains all the UI, feature and section components. The components folder contains another folder called `lib/ui` and in there we can find all the **`shadcn/ui`** components that were installed and used in this project. 

🔴 **Before adding a new shadcn component, make sure that it is not present in the directory.** 🔴 

- **`configuration`**: The configuration folder contains all configuration files for current dependencies (nextAuth, prisma) and future dependencies that will be installed in this project. Go take a look at the current files in there to better understand how prisma and nextAuth are setup. 

- **`constants`**: This name is self explanatory. This folder will contain all the constants of our projects, whether it be in the form of functions or literal `const`, we will put them in there. 

- **`controllers`**: The controllers folder is one of the most crucial folders in the repo as it will contain all of the server actions of this repo. Think of them as a set of methods that are executed on the server and that interact with services. Visit [NextJS's Server Action](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations) Doc page to learn more. 

- **`errors`**: This folder will contain all the errors that can be thrown in the project. Defining project specific errors can be quite useful in order to organize the log of the application. Everyone should be aware of the different types of errors that can happen and how to mitigate them. ⚠️ Therefore make sure to look at this folder regularly. 

- **`hooks`**: The hooks folder contains custom React hooks that are used throughout the project. These hooks can encapsulate common functionality, such as fetching data, managing state, or interacting with APIs, and make it reusable across different components. By organizing them in this folder, it's easier to maintain and update the logic shared across the application. Note that hooks are always called client side.

- **`services`**: The services folder is where you'll find the business logic of the application. This can include functions and classes that interact with external APIs, handle data processing, or manage other core functionalities of the app. Organizing these operations into services helps keep the codebase clean and separates concerns, making it easier to test and maintain.

- **`utils`**: The utils folder contains utility functions and helper classes that are used across the application. These can include formatting functions, validation functions, or any other small pieces of logic that are used in multiple places. Keeping them in a separate folder helps avoid code duplication and makes it easier to find and use these utilities when needed. Utilities are typically stateless pieces if logic.