# Prerequisites
Before getting started, make sure you have the following software and tools installed on your machine:

**[Node.js]**(https://nodejs.org/) (v14.0 or higher)
**[npm]**(https://www.npmjs.com/) (v6.0 or higher) - It comes with Node.js.

# Getting Started
Follow these steps to clone, install, and run the project locally on your machine.

## Clone the Repository:

Open your terminal and run the following command to clone the project repository to your local machine:

> git clone https://github.com/soufianeargane/Authentification-JWT-Express

## Navigate to the Project Directory:

Change your working directory to the project folder:

> cd Authentification-JWT-Express

## Install Dependencies:

Use npm to install the project dependencies listed in the package.json file:

> npm install

## Configure Environment Variables:

Create a .env file in the project root directory to store your environment variables. You can use the .env.example file as a template.

> cp .env.example .env

Open the .env file and set the required variables, such as your database connection details and JWT secret.

## Start the Application:

To start the application, run the following command:

> npm start

The application should now be running on http://localhost:3000. You can consume the API endpoints now in your front-end app or postmen

