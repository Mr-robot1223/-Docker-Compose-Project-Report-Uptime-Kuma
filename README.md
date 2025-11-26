# Docker-Compose-Project-Report-Uptime-Kuma

Course: CYB-3353 System Administration <br>
Student: Fayaz Noori <br>
Project: 2

 
1. **Introduction**

For this project, I deployed Uptime Kuma, a lightweight uptime monitoring tool, using Docker and Docker Compose on my macOS system. The goal of this assignment was to install Docker, set up a containerized application, and document the process so another student could follow the same steps.
My approach was to create a clean directory for the project, write a simple docker-compose.yml file, deploy the container, and verify everything through both the Terminal and the Docker Desktop interface. I also added a real monitor inside Uptime Kuma to confirm the application was functioning correctly.

**2. Installing Docker Desktop on macOS**

I downloaded Docker Desktop for Mac (Apple Silicon) from the Docker website and installed it using the default recommended settings. After installation, I launched Docker Desktop and waited until the status showed “Docker Desktop is running.

To make sure Docker and Docker Compose were working, I ran the following commands in Terminal:
docker --version
docker compose version
Both returned valid version numbers, and the installation was successful


**3. Installing Docker Desktop on macOS**

I downloaded Docker Desktop for Mac (Apple Silicon) from the Docker website and installed it using the default recommended settings. After installation, I launched Docker Desktop and waited until the status showed “Docker Desktop is running.”

To make sure Docker and Docker Compose were working, I ran the following commands in Terminal:
docker --version
docker compose version

Both returned valid version numbers, and the installation was successful.

**4. docker-compose.yml File**

Below is the exact Compose file I used to run Uptime Kuma:
version: "3.9"

services:
  uptime-kuma:
    image: louislam/uptime-kuma:latest
    container_name: uptime-kuma
    ports:
      - "3001:3001"
    volumes:
      - uptime-kuma-data:/app/data
    restart: always

volumes:
  uptime-kuma-data:
This file tells Docker to download the latest Uptime Kuma image, map port 3001, create a persistent volume for data, and always restart the container if it stops.

**5. Deploying Uptime Kuma**

To deploy the application, I ran:
docker compose up -d
Docker automatically pulled the image layers, created a volume, set up the container, and started the service in the background. I confirmed that everything was running correctly with:
docker ps
The output showed the container running on port 3001 and marked as “healthy.”

**6. Accessing the Uptime Kuma Dashboard**

Once the container was running, I opened the browser and visited:
http://localhost:3001 

Uptime Kuma loaded successfully, and I set up my administrator account. The interface is simple to use and immediately showed the main dashboard after login.

**7. Adding a Monitor**

To test the application, I added a real monitor: <br>
•	Type: HTTP(s) <br>
•	Name: Google <br>
•	URL: https://www.google.com <br>
•	Interval: 60 seconds
Within a few seconds, Uptime Kuma reported the site as UP, showing its response time and an uptime graph. This confirmed that the application was fully operational.

**8. Verification in Docker Desktop**

I opened Docker Desktop to check the container. The uptime-kuma container looked under the Containers tab, with a green running status indicator. The logs also showed clean startup messages and no errors. Port mapping and volume creation were exactly as expected.
This visual confirmation helped ensure that the application was running smoothly and that Docker handled the deployment correctly.

**9. Conclusion**
   
This project strengthened my understanding of Docker and Docker Compose, especially how to deploy real applications with just a few configuration lines. Uptime Kuma was simple to set up yet practical, and seeing it run inside a container gave me a better appreciation for how flexible containerized applications can be.
I now feel more confident working with Docker, creating Compose files, and troubleshooting authentication and deployment issues. This workflow will be useful for future system administration tasks and more advanced deployments.


*10. Screenshots*

Below are the screenshots documenting the process:
• Docker Desktop – Running Container
<img width="1800" height="1169" alt="Screenshot 2025-11-25 at 4 04 23 PM" src="https://github.com/user-attachments/assets/2d339f68-fb35-4340-a292-e583e81f8ec7" />

• Uptime Kuma Dashboard – Google Monitor
<img width="1800" height="1168" alt="Screenshot 2025-11-25 at 4 12 23 PM" src="https://github.com/user-attachments/assets/95ce044a-fa34-4aa7-9de8-7d526a086d7e" />
Terminal Output – Successful Deployment
<img width="1800" height="1169" alt="Screenshot 2025-11-25 at 4 05 45 PM" src="https://github.com/user-attachments/assets/a66781a9-f926-436e-882a-ea42a1d7c0a6" />
