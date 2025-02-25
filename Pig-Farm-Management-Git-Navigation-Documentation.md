Pig Farm Management Git Navigation Documentation
====================================================

This document is designed to guide team members—especially beginners—through setting up the project locally, contributing to the codebase, and understanding how our development workflow and deployment process work. Follow these detailed steps to get started and collaborate effectively.

Table of Contents
-----------------

*   [Project Overview](#project-overview)
*   [System Architecture](#system-architecture)
*   [Local Development Environment Setup](#local-development-environment-setup)
*   [Branching and Contribution Workflow](#branching-and-contribution-workflow)

Project Overview
----------------

The system supports **two modes**:

*   **Local Development Mode:** Where you run your own local MongoDB and Node.js server for active development and testing.
*   **Production Mode:** Hosted on Render.com, where stable code from the main branch runs and interacts with MongoDB Atlas.

System Architecture
-------------------

### Components

1.  **MongoDB Database:**
    *   _Local Instance:_ For development and testing on your machine.
    *   _Cloud Instance (Atlas):_ For production, managed via Render.com.
2.  **Node.js Backend:**
    *   Provides API endpoints and serves the frontend.
    *   Uses environment-specific configuration from a `.env` file.
3.  **Docker:**
    *   Containers ensure that your local and production environments are identical.
    *   A `Dockerfile` and `docker-compose.yml` file help set up and run the app with minimal configuration changes.

### How It Works Together

**Local Mode:** Your local machine runs both the frontend and backend. The application connects to a local MongoDB instance (or a Docker container running MongoDB) using settings defined in your `.env` file.

**Production Mode:** When changes are merged into the main branch, Render.com automatically builds and deploys the app. It connects to a MongoDB Atlas database and uses environment variables set up in Render’s dashboard.

Local Development Environment Setup
-----------------------------------

### Prerequisites

Before you begin, please ensure you have the following installed:

*   **Git:** To clone the repository.
*   **Node.js (v14 or later):** To run the backend server.
*   **MongoDB:** Installed locally or via Docker.
*   **Docker:** For running the app in containers, ensuring environment consistency.

### Step-by-Step Setup

#### 1\. Clone the Repository

Open your terminal and run:

    git clone https://github.com/brodynelly/paal-test.git
    cd paal-test

This command downloads the project files and navigates into the project directory.

#### 2\. Install Dependencies

In the project directory, install all necessary Node.js packages by running:

    npm install


#### 3\. Configure the `.env` File

Create a file named `.env` in the project’s root directory. This file will store environment-specific variables. For local development, add the following:

    # Local Development Environment
    MONGODB_URI=mongodb://localhost:27017/mongodb_test
    PORT=3005
    FRONTEND_URL=http://localhost:3000

**MONGODB\_URI:** The URL where your local MongoDB instance is running.  
**PORT:** The port your Node.js server will listen on.  
**FRONTEND\_URL:** The URL used by the frontend to communicate with the backend.

#### 4\. Set Up and Run the Local MongoDB Instance

If you have MongoDB installed locally:

*   Simply start MongoDB using the docker compose component directly in the repos directory, run the command line:

    docker compose up -d

#### 5\. Start the Application Locally

Now that your environment is configured and MongoDB is running, start your Node.js server:

    npm run dev

Your backend server should now be running on [http://localhost:3005](http://localhost:3005). Open this URL in your browser to verify that the server is operational.


Branching and Contribution Workflow
-----------------------------------

### Git Branches Explained

Our project uses a simple branching strategy to keep development organized:

*   **main Branch:**
    *   This is our production-ready branch.
    *   Code merged here is deployed to Render.com and connects to the MongoDB Atlas instance.
*   **LocalDev Branch:**
    *   This branch is for ongoing development.
    *   Active features and bug fixes are merged into this branch.
    *   It is deployed locally.

### How to Contribute

#### 1\. Create a Feature or Bugfix Branch

Always create a new branch from the **LocalDev** branch when starting work:

    git checkout dev
    git pull origin dev  # Ensure you have the latest changes
    git checkout -b feature/your-feature-name

Use a descriptive name for your branch, such as `feature/add-user-authentication` or `bugfix/fix-login-error`.

#### 2\. Work Locally

Make changes, add new features, or fix bugs in your branch. Test your changes thoroughly using your local environment.

#### 3\. Commit and Push Your Changes

Once you’re satisfied with your changes, commit them with a clear message:

    git add .
    git commit -m "Description of your changes"
    git push origin feature/your-feature-name

#### 4\. Open a Pull Request (PR)

After pushing your branch, open a PR targeting the **LocalDev** branch:

*   Navigate to the repository on GitHub.
*   Click on "New pull request."
*   Select your branch as the source and **dev** as the target.
*   Provide a clear description of the changes and any relevant testing details.

Conclusion
----------

This documentation is designed to be a comprehensive guide for all team members—from beginners to experienced developers. By following these step-by-step instructions, you’ll be able to set up your local development environment, contribute code confidently, and understand how our dual-mode development process works. Our branching strategy and deployment process ensure that the project remains stable while allowing continuous improvements.

Happy coding and welcome to the team!