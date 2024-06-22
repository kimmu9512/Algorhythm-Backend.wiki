# Algorhythm Backend Server

## Overview
Welcome to the backend server documentation for **Algorhythm**. This backend server is responsible for handling API requests, managing the database, and providing secure authentication. It is built with Node.js and PostgreSQL, ensuring a scalable and efficient solution for our application.

## Table of Contents
1. [Getting Started](#getting-started)
2. [Project Structure](#project-structure)
3. [API Endpoints](#api-endpoints)
4. [Database Schema](#database-schema)
5. [Authentication](#authentication)
6. [Environment Configuration](#environment-configuration)
7. [Deployment](#deployment)
8. [Contributing](#contributing)
9. [License](#license)


## Getting Started
### Prerequisites
- Node.js (version 14 or higher)
- PostgreSQL ( uses the pg library version 8.11.3 to connect to PostgreSQL. Ensure that your PostgreSQL server version is compatible with this library.)
- [Optional] Docker
### Installation
1. Clone the repository:
    ```sh
    git clone https://github.com/kimmu9512/Algorhythm-Backend.git
    cd Algorhythm-Backend
    ```

2. Install dependencies:
    ```sh
    npm install
    ```

3. Set up the environment variables:
    Create a `.env` file in the root directory and add a copy contents of .env.example and fill it in with your own.  For detailed instructions on what values to use, refer to the [environment configuration guide](https://github.com/kimmu9512/Algorhythm-Backend/wiki/Configuring-environment-variables).
    <details>
    <summary><strong>Environment Configuration Guide</strong></summary>


4. Initialize the database:
    ```sh
    npm run migrate
    ```

5. Start the development server:
    ```sh
    npm run dev
    ```
