# docker-multi-tier-application-deployment
WordPress and MySQL Multi-Tier Application with Docker 🚀
This guide provides a comprehensive, step-by-step walkthrough for deploying a multi-tier WordPress application using Docker containers. It focuses on connecting a WordPress frontend to a MySQL backend, leveraging a custom Docker network and ensuring data persistence.

Key Features & What You'll Learn
Multi-Tier Architecture: Understand how to run a complete application stack (frontend and backend) using separate, interconnected containers.

Custom Docker Networking: Create a dedicated bridge network (wordpress-net) to allow containers to communicate securely using their service names.

Data Persistence with Volumes: Learn to create a local directory and mount it to the WordPress container's /var/www/html to ensure that all your website data is saved on the host machine.

Container Configuration via Environment Variables: See how to configure both MySQL and WordPress containers with environment variables for a streamlined setup.

Verification Steps: Use Docker commands to verify that your containers are running, networks are configured correctly, and data volumes are mounted as expected.

Getting Started
Follow these commands to get your WordPress and MySQL application up and running.

1. Create the custom Docker network
This network provides an isolated environment for your containers to communicate with each other.

docker network create wordpress-net

2. Create the host directory for WordPress data
This directory will be used to persist your WordPress website data.

mkdir -p /mnt/wpdata

3. Deploy the MySQL backend container
This command runs a MySQL container named unnatidata on the wordpress-net network. It sets up the root password, a new database (wpdatabase), and a new user (wpuser) with a specific password.

docker run --name unnatidata --network wordpress-net -e MYSQL_ROOT_PASSWORD=root_password -e MYSQL_DATABASE=wpdatabase -e MYSQL_USER=wpuser -e MYSQL_PASSWORD=app_password -d mysql:5.7

4. Deploy the WordPress frontend container
This command runs the WordPress container named unnatiweb and connects it to the wordpress-net network. It maps port 18080 from the host to the container's port 80, and mounts the /mnt/wpdata directory to the container's /var/www/html. This is crucial for data persistence.

docker run --name unnatiweb --network wordpress-net -p 18080:80 -v /mnt/wpdata:/var/www/html -d wordpress

5. Complete the WordPress web installation
Open your web browser and navigate to http://localhost:18080. On the WordPress installation page, use the following database settings:

Database Host: unnatidata (The container's name acts as the hostname on the custom network)

Database Name: wpdatabase

Username: wpuser

Password: app_password

After filling in the site title and creating an admin user, your multi-tier WordPress application will be ready to use.

Conclusion
By following this guide, you have successfully deployed a multi-tier WordPress application using Docker. This approach not only provides a clean and isolated environment for your services but also ensures that your application data remains persistent, making it an ideal setup for development, testing, and production environments. This method highlights the power of Docker for creating scalable, reproducible, and easily manageable application stacks.

Keywords for Visibility
#WordPress #Docker #DevOps #MySQL #Containerization #MultiTierApplication #DockerCompose #Networking #DockerVolume #TechGuide #Tutorial #README
