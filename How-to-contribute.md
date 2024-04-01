## Code Structure :file_folder:

### Prisma
The `prisma` directory is integral to our database operations, containing the schema and seeding mechanisms:

- **`schema.prisma`**: 🗂 This file defines the database schema for PostgreSQL. It includes the data models, their properties, relationships, and the configuration for database connections. 

- **`seed.ts`**: 🌱 This TypeScript script is responsible for populating the database with initial data. 

### Public Folder

folder in a Next.js project is designated for static files. Anything you put in this folder can be accessed directly via the URL, without the need for server-side processing. Here's a detailed look:

### SRC

The src folder is the core of the application. It contains all the code for controllers, configurations, hooks and etc. Here is a detailed explanation for each of these folders:

- **`app`**: This corresponds to the app directory as documented on the NextJs documentation page. Its structure is explained in detail over there so please, take the time to read up. 📖 
- **`components`**: The components section contains another folder called `lib/ui` and in there we can find all the **`shadcn/ui`** components that were installed and used in this project. 

🔴 **Before installing a new component, make sure that it is not present in the directory.** 🔴 
- **`configuration`**: The configuration folder contains all configuration files for current dependencies (nextAuth, prisma) and future dependencies that will be installed in this project. Go take a look at the current files in there to better understand how prisma and nextAuth are setup. 
- **`constants`**: This name is self explanatory. This folder will contain all the constants of our projects, whether it be in the form of functions or literal `const`, we will put them in there. 
- **`controllers`**: The controllers folder is one of the most crucial folders in the repo as it will contain all of the server actions of this repo. Think of them as a set of methods that are executed on the server and that interact with services. Visit [NextJS's Server Action](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations) Doc page to learn more. 
- **`errors`**: This folder will contain all the errors that can be thrown in the project. Defining project specific errors can be quite useful in order to organize the log of the application. Everyone should be aware of the different types of errors that can happen and how to mitigate them. ⚠️ Therefore make sure to look at this folder regularly. 

- **`hooks`**: The hooks folder contains custom React hooks that are used throughout the project. These hooks can encapsulate common functionality, such as fetching data, managing state, or interacting with APIs, and make it reusable across different components. By organizing them in this folder, it's easier to maintain and update the logic shared across the application.

- **`services`**: The services folder is where you'll find the business logic of the application. This can include functions and classes that interact with external APIs, handle data processing, or manage other core functionalities of the app. Organizing these operations into services helps keep the codebase clean and separates concerns, making it easier to test and maintain.

- **`utils`**: The utils folder contains utility functions and helper classes that are used across the application. These can include formatting functions, validation functions, or any other small pieces of logic that are used in multiple places. Keeping them in a separate folder helps avoid code duplication and makes it easier to find and use these utilities when needed.