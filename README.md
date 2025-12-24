# 🐳 Dockerized WordPress with MySQL

A production-like WordPress setup containerized using Docker Compose. This project demonstrates packaging a full LEMP (Linux, Nginx, MySQL, PHP) stack into portable, isolated containers.

## 📋 Project Overview

This project automates the deployment of a WordPress site by defining its infrastructure—the web server, application, and database—as code in a `docker-compose.yml` file. With a single command, you can spin up an identical, secure WordPress environment anywhere Docker runs.

**Core Objective**: To master containerization fundamentals, a cornerstone of modern DevOps practices, by moving from manual/Ansible-based setups to declarative, containerized infrastructure.

## 🏗️ Architecture

The application uses a multi-container architecture where each service runs in isolation, communicating over a secure internal network.

 "Docker Host (Your Machine/Server)"
        A[User Browser] --> B["Nginx Container<br>(Port 8080:80)"];
        B --> C["WordPress Container<br>(PHP-FPM)"];
        C --> D["MySQL Container<br>(Database)"];


🛠️ Technology Stack

Component --->	Technology --->	Purpose
Orchestration --->	Docker Compose --->	Defines and manages multi-container applications
Web Server ---> Nginx (Alpine Image) --->	Handles HTTP requests and serves static assets
Application --->	WordPress (Official Image) --->	The core CMS with PHP 8.3
Database --->	MySQL 8.4 --->	Persistent data storage for WordPress
Networking --->	Docker Bridge Network --->	Enables secure communication between containers

📂 Project Structure

dockerized-wordpress/
├── docker-compose.yml       # Main file defining services, networks, and volumes
├── .env.example             # Template for environment variables (DB passwords)
├── README.md                # This documentation file
└── (Optional: You can add configs for Nginx/PHP here)

🚀 Quick Start & Deployment

Getting your WordPress site running takes less than 5 minutes.

Prerequisites

- Docker and Docker Compose installed.
- A terminal (Command Line).

Step-by-Step Instructions

1. Clone and enter the project directory:

git clone https://github.com/your-username/dockerized-wordpress.git
cd dockerized-wordpress

2. Start the containers:

This single command pulls the images and starts WordPress and MySQL in the background.

docker-compose up -d

3. Verify the containers are running:

docker-compose ps

You should see two containers with a state of Running.

4. Complete the WordPress installation:

Open your browser and go to: http://localhost:8080

Follow the famous 5-minute WordPress installation.

Crucial Note: When asked for the Database Host, enter db (the name of the MySQL service in docker-compose.yml), not localhost.

5. Access your site:

WordPress Frontend: http://localhost:8080

WordPress Admin: http://localhost:8080/wp-admin


📜 The docker-compose.yml File

This is the heart of the project. It declaratively defines the entire application stack.

services:
  # MySQL Database Service
  db:
    image: mysql:8.4
    container_name: wordpress_db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: ${DB_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql # Persists database data

  # WordPress Application Service
  wordpress:
    image: wordpress:latest
    container_name: wordpress_app
    restart: always
    depends_on:
      - db # Waits for the database to be ready
    ports:
      - "8080:80" # Maps host port 8080 to container port 80
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: ${DB_PASSWORD}
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wp_data:/var/www/html # Persists WordPress themes/plugins

# Define named volumes for data persistence
volumes:
  db_data:
  wp_data:

🔧 Common Operations

Task	Command

Start the stack	docker-compose up -d

Stop the stack	docker-compose down

View logs	docker-compose logs -f (Follow)

Stop & remove everything (including volumes)	docker-compose down -v

Access MySQL shell	docker-compose exec db mysql -u root -p

Rebuild images	docker-compose build

🐛 Troubleshooting

"Port 8080 is already in use": Change the first port in the ports: mapping (e.g., - "8081:80") in docker-compose.yml.

"Connection to database failed":

Ensure the db container is running: docker-compose ps.

Double-check you used db as the database host during WordPress install.

"Invalid username or token" when pushing to GitHub: Use a GitHub Personal Access Token (PAT) instead of your account password.

📈 What I Learned (Project Outcomes)

Through this project, I successfully transitioned from manual/server-based deployments to containerization, achieving the following:

Docker Fundamentals: Gained hands-on experience with core Docker concepts: images, containers, volumes, and networks.

Infrastructure as Code (IaC): Learned to define an entire application environment (WordPress + MySQL) declaratively in a docker-compose.yml file.

Service Isolation & Networking: Understood how separate containers (wordpress and db) can communicate securely via a Docker network using service names.

Development-Production Parity: Created a setup that runs identically on my local machine, a cloud server, or any system with Docker, eliminating "it works on my machine" problems.
DevOps Mindset: Applied the principle of automating infrastructure to make it reliable, reproducible, and version-controllable.

🚀 Next Steps

This project lays the foundation for more advanced topics:

Add a reverse proxy (like Traefik or Nginx Proxy Manager) to handle SSL/TLS termination.
Convert this stack to Kubernetes manifests (Deployments, Services, Ingress) to learn orchestration.

Implement a CI/CD pipeline (with GitHub Actions) to automatically build and deploy the Docker image.

👨💻 Author

Alan Varghese

