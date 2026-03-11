![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![Bash](https://img.shields.io/badge/bash-%23121011.svg?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Linux](https://img.shields.io/badge/linux-%23FCC624.svg?style=for-the-badge&logo=linux&logoColor=black)




# Docker Learning Repository

## 🛠️ Concepts & Benefits
In this repo, I practiced basic **Docker** commands to better understand container management. I explored key differences like **Images vs. Containers** and the efficiency of **Docker vs. VMs**.

## 💻 Essential Commands
I mastered the following workflow to build and run environments:

### Image Creation
* `docker build -t <name>`: To build images from a Dockerfile.
* `docker images`: To list all local images.

### Container Lifecycle
* `docker run`: To start a container instance.
* `docker ps`: To monitor active containers.

## 🌐 Collaboration with Docker Hub
I understood how to use **Docker Hub** to host my images and enable a collaborative environment using:
* `docker push`
* `docker pull`

  
## 🌐 Port Mapping & Live Access

I learned how to bridge the gap between the isolated container network and the host machine. By using the `-p` flag, I can map a container's internal port to a specific port on my local machine, making the application **"live"** and accessible via browser.

**Example:**
`docker run -d -p 8080:80 my-web-app`

> This maps the container's port 80 to my local `localhost:8080`.

---

## 🛠️ Extended Docker Cheat Sheet

Beyond the basics, I practiced these essential commands to maintain a clean and efficient development environment:

| Category | Command | Description |
| :--- | :--- | :--- |
| **Lifecycle** | `docker stop <id>` | Gracefully stops a running container. |
| **Lifecycle** | `docker start <id>` | Restarts a stopped container. |
| **Cleanup** | `docker rm <id>` | Removes a specific container. |
| **Cleanup** | `docker rmi <id>` | Deletes an image from local storage. |
| **Cleanup** | `docker system prune` | **The "Nuke" command:** Cleans up all unused data (containers, networks, images). |
| **Inspection** | `docker logs <id>` | Displays the standard output (logs) of a container. |
| **Execution** | `docker exec -it <id> bash` | Opens an interactive terminal inside a


![docker image](https://github.com/user-attachments/assets/25806a67-fd41-41f5-bd27-8fec6df808f6)
![Visual Studio Code](https://img.shields.io/badge/Visual%20Studio%20Code-0078d7.svg?style=for-the-badge&logo=visual-studio-code&logoColor=white)![vscode docker](https://github.com/user-attachments/assets/8226f0a5-efa5-449f-8224-dacd3b280842)

![dockerhub](https://github.com/user-attachments/assets/9ebdbac0-65c2-4a3b-97cb-b9484d1ca9b7)
![frontend](https://github.com/user-attachments/assets/885e412d-329e-4ce7-8f16-31444dd9b355)
