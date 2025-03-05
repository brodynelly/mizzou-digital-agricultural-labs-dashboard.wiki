
Pig Farm Management System
==========================

Development, Database Backup, and Migration Documentation
---------------------------------------------------------

This comprehensive document explains our project’s development workflow, how to set up and contribute to the system locally, and the in-depth process for backing up and migrating the MongoDB database. It also covers our Docker setup with a replica set and internal authentication. Everything is explained step by step so that even beginners can easily understand and contribute.

* * *

Table of Contents
-----------------

1.  [Project Overview](#project-overview)
2.  [System Architecture](#system-architecture)
3.  [Local Development Environment Setup](#local-dev-setup)
4.  [Branching and Contribution Workflow](#branching-workflow)
5.  [Docker & MongoDB Replica Set Setup](#docker-setup)
6.  [Database Backup & Migration](#backup-migration)
7.  [Running the Application](#running-application)
8.  [Troubleshooting and FAQ](#faq)

Project Overview
----------------

The **Pig Farm Management System** is a web-based application that uses the following technologies:

*   **MongoDB:** Stores data for farms, barns, stalls, pigs, and various time series metrics (health status, fertility, heat status, posture, BCS, vulva swelling, and breath rate).
*   **Node.js:** Provides the backend server with REST API endpoints for data interaction.
*   **Docker:** Containerizes the entire application ensuring consistency between development and production environments.
*   **Render.com:** Hosts the production version, which connects to MongoDB Atlas.

There are two primary development modes:

*   **Local Development Mode:** Team members run a local MongoDB instance and the Node.js server. This mode is used for active development and testing.
*   **Production Mode:** The main branch is deployed automatically on Render.com, connecting to an online MongoDB Atlas database.

System Architecture
-------------------

### Components

1.  **MongoDB Database:**
    *   _Local Instance:_ For development, running on your machine or via Docker.
    *   _Cloud Instance (Atlas):_ For production deployment.
2.  **Node.js Backend:**
    *   Hosts REST API endpoints.
    *   Serves frontend files (if applicable).
    *   Uses environment variables from a `.env` file to differentiate between local and production settings.
3.  **Docker:**
    *   Containerizes MongoDB and the Node.js server.
    *   Ensures consistency across environments by loading configuration from a `.env` file automatically.
    *   Utilizes Docker Compose to manage multiple services and define internal networks via a network bridge.
4.  **Render.com:**
    *   Automatically deploys the main branch for production.
    *   Connects to MongoDB Atlas using production environment variables.

**Canvas Explanation:**

Each Docker container (MongoDB, backend, and frontend) operates on its own internal network bridge. This means they communicate securely with each other via a virtual network, isolated from your host network. The configuration is defined in our `docker-compose.yml` file, ensuring that environment variables from our `.env` file replace placeholders dynamically, making the system portable and consistent.

Local Development Environment Setup
-----------------------------------

### Prerequisites

*   **Git:** For cloning the repository.
*   **Node.js (v14+):** To run the backend server.
*   **MongoDB:** Installed locally or run via Docker.
*   **Docker (Optional):** For containerized development.

### Step-by-Step Setup

#### 1\. Clone the Repository

    git clone https://github.com/yourusername/pig-farm-management.git
    cd pig-farm-management

This command downloads the project files and navigates into the project directory.

#### 2\. Install Dependencies

    npm install

This command installs all necessary Node.js packages as defined in `package.json`.

#### 3\. Configure the `.env` File

Create a `.env` file in the project root with the following content for local development:

    # Local Development Environment
    MONGODB_URI=mongodb://localhost:27017/pigFarmDB
    PORT=3000
    FRONTEND_URL=http://localhost:3000

These variables tell the Node.js server where to find the MongoDB instance and on which port to run.

#### 4\. Start MongoDB

If MongoDB is installed locally, run:

    mongod

Alternatively, run MongoDB via Docker:

    docker run --name pigfarm-mongo -p 27017:27017 -d mongo:latest

#### 5\. Start the Application

    npm start

Your backend server should now be running at [http://localhost:3000](http://localhost:3000). If there is a frontend component, ensure it’s also configured to connect to this URL.

Branching and Contribution Workflow
-----------------------------------

### Git Branches

We use a simple branching strategy to keep our codebase organized:

*   **main Branch:** Production-ready code deployed on Render.com. It connects to MongoDB Atlas.
*   **dev Branch:** Ongoing development work. All feature branches and bug fixes should be merged here for integration testing.

### How to Contribute

#### 1\. Create a New Branch

    git checkout dev
    git pull origin dev
    git checkout -b feature/your-feature-name

Always create your branch from **dev** and use descriptive branch names (e.g., `feature/add-user-auth` or `bugfix/fix-login`).

#### 2\. Work Locally and Test Your Changes

Make changes and test thoroughly using your local environment.

#### 3\. Commit and Push

    git add .
    git commit -m "Description of your changes"
    git push origin feature/your-feature-name

#### 4\. Open a Pull Request (PR)

Open a PR on GitHub targeting the **dev** branch. Provide a clear description and any testing details.

#### 5\. Code Review and Merge

Team members will review your PR. Once approved, merge it into the **dev** branch.

#### 6\. Promote to Production

When **dev** is stable and fully tested, open a PR from **dev** to **main**. Once merged, Render.com deploys the production code automatically.

Docker & MongoDB Replica Set Setup
----------------------------------

### Docker Compose Configuration

Our `docker-compose.yml` file sets up all necessary services: MongoDB, the backend server, and the frontend (if applicable). It automatically loads the `.env` file from the repository root, replacing placeholders with actual environment variable values.

This ensures consistency across environments and enables a seamless switch between local development and production.

### MongoDB Replica Set with Authentication

Even if we run a single MongoDB node, it is configured as a replica set (`rs0`) for future scalability. Internal authentication is enabled using a key file.

    version: "3.8"
    services:
      mongo:
        image: mongo:latest
        container_name: ${DATABASE_HOST}
        restart: always
        env_file: .env
        environment:
          MONGO_INITDB_ROOT_USERNAME: ${MONGO_INITDB_ROOT_USERNAME}
          MONGO_INITDB_ROOT_PASSWORD: ${MONGO_INITDB_ROOT_PASSWORD}
          MONGO_INITDB_DATABASE: ${DATABASE_COLLECTION}
        ports:
          - ${DATABASE_PORT}:27017
        networks:
          - app-net
        volumes:
          - database-v:/data/db
          - ./database/sslkey/security.keyFile:/etc/secrets/security.keyFile:rw
        command: [ "mongod", "--replSet", "rs0", "--auth", "--keyFile", "/etc/secrets/security.keyFile" ]
    networks:
      app-net:
        driver: bridge
    volumes:
      database-v:
    

**Explanation:** The MongoDB container mounts a persistent volume for data, and a key file (`security.keyFile`) is generated and mounted for secure authentication between nodes. The replica set is initiated manually with `rs.initiate()` after the container starts.

### Creating the Authentication SSL Key

1.  **Create the Directory:**
    
        mkdir -p ./database/sslkey
    
2.  **Generate the Key File:**
    
        openssl rand -base64 756 > ./database/sslkey/security.keyFile
    
3.  **Set Permissions:**
    
        chmod 600 ./database/sslkey/security.keyFile
    
4.  **Verify the Key File:**
    
        cat ./database/sslkey/security.keyFile
    

Database Backup & Migration Documentation
-----------------------------------------

### Overview

Our project uses Docker to run a MongoDB local instance, ensuring consistency in development environments. To synchronize data across team members, we automate the backup process by:

*   Dumping the MongoDB database using `mongodump`.
*   Archiving the backup with a timestamp.
*   Committing and pushing the backup archive to the `LocalDev` branch on GitHub.

This allows any team member to pull the latest backup and restore it on their local machine using `mongorestore`.

### Running the Database

#### Starting the MongoDB Container

    docker compose up -d

This command reads the `docker-compose.yml` file and starts the MongoDB container, ensuring it is available on `localhost:27017`.

### Backup Process Overview

We use an automated script named `backup_to_github.sh` to perform the following steps:

1.  **Database Dump:** The script runs `mongodump` inside the MongoDB container via `docker exec` to export the database to a backup directory.
2.  **Copying the Backup to the Host:** The script uses `docker cp` to copy the backup from the container to a designated folder on the host machine (e.g., `./backup`).
3.  **Archiving the Backup:** The backup folder is compressed into a timestamped archive (e.g., `mongo-backup-YYYYMMDDHHMMSS.tar.gz`).
4.  **Committing to GitHub:** The script switches to the `LocalDev` branch, commits the backup archive, and pushes it to GitHub. This ensures that everyone uses the same data set.

### How to Use the Backup Script

1.  **Make the Script Executable:**
    
        chmod +x backup_to_github.sh
    
2.  **Configure Git:**
    
    Ensure your Git environment is set up for non-interactive pushes (using SSH keys or credential helpers).
    
3.  **Run the Backup Script:**
    
        ./backup_to_github.sh
    
4.  **Restoring Backups:**
    
    To restore the database on any machine:
    
    *   Pull the latest commit from the `LocalDev` branch.
    *   Extract the backup archive.
    *   Use `mongorestore` to import the data into your local MongoDB instance.
    

### Step-by-Step Execution of MongoDB Backup

1.  **Launch MongoDB:** When you run `docker-compose up -d`, Docker Compose starts the MongoDB container with a persistent volume (e.g., `./data/db`).
2.  **Dump the Database:** The backup script runs a command such as:
    
        docker exec mongo_container mongodump --out /data/backup
    
3.  **Copy the Dump:** The script uses `docker cp` to transfer the backup from the container to a host directory.
4.  **Archive the Backup:** The backup folder is compressed into a timestamped archive.
5.  **Commit to GitHub:** The script checks out the `LocalDev` branch, commits the archive with a message including the timestamp, and pushes it.
6.  **Restore (if needed):** Pull the latest backup from GitHub, extract it, and run `mongorestore` to restore your local database.

### Benefits and Considerations

*   **Consistency:** All team members work with the same dataset, ensuring reliable development.
*   **Ease of Use:** The backup process is automated and requires minimal manual intervention.
*   **Version Control:** Backups are stored in Git, enabling tracking of changes over time.
*   **Repository Size:** Monitor the frequency of backups to avoid large repository sizes; this method is intended for lightweight development data.

Running the Application
-----------------------

### Steps to Start the Development Environment

1.  **Start Docker Containers:**
    
        docker-compose up -d
    
    This starts all containers (MongoDB, backend, and frontend) in the background.
2.  **Initiate the MongoDB Replica Set:**
    
    Connect to MongoDB with the admin credentials (from your `.env`) and run:
    
        mongosh "mongodb://<username>:<password>@mongo:27017/admin?authSource=admin"
        rs.initiate({
          _id: "rs0",
          members: [
            { _id: 0, host: "mongo-c:27017" }
          ]
        })
    
    Verify with `rs.status()`.
    
3.  **Seed the Database (Optional):**
    
    If the database is empty, you can load sample data by executing:
    
        docker exec -it server-c /bin/bash
        npm run seed
    
    This runs the seed script inside the Docker container.
    
4.  **Start the Development Servers:**
    
    Make sure the frontend is running on port 3000 and the backend on port 5005 (or as specified in your `.env`).
    
    Access the application via [http://localhost:3000](http://localhost:3000).
    
5.  **Verify Connectivity:**
    *   Check running containers with `docker ps`.
    *   View logs if needed: `docker-compose logs mongo`.

Troubleshooting and FAQ
-----------------------

### Q: My local server isn’t connecting to MongoDB. What should I do?

**A:** Ensure MongoDB is running (use `mongod` or check Docker with `docker ps`). Verify the `MONGODB_URI` in your `.env` file is correct.

### Q: I made changes but they’re not showing up. How do I fix this?

**A:** Restart the server, clear your browser cache, and ensure your branch is up-to-date with `git pull origin dev`.

### Q: I’m confused by Git branches. How can I learn more?

**A:** Review introductory guides on Git and GitHub. There are many tutorials online that explain branching, pull requests, and merging in detail.

Conclusion
----------

This documentation provides an in-depth look at our development workflow, Docker and MongoDB configuration, and our backup & migration processes. By following these detailed instructions, every team member—from beginners to advanced developers—can easily set up their local environment, contribute to the codebase, and ensure that the database remains consistent across machines.

Happy coding and welcome to the team!