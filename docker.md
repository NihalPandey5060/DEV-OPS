# Docker Lab Practical Notes

A beginner-friendly, copy-paste guide for creating a simple webpage, packaging it with Docker, running it as a container, and pushing/pulling the image through Docker Hub.

> **Example project:** `docker-web`  
> **Technology:** HTML + CSS + Nginx  
> **Host URL:** `http://localhost:8080`

---

## 1. Docker basics

| Term | Meaning |
|---|---|
| Docker | Platform used to build and run containers |
| Image | Read-only template used to create containers |
| Container | An isolated instance created from an image |
| Dockerfile | Text file containing instructions to build an image |
| Docker Hub | Online registry for storing and sharing images |
| Nginx | Web server that serves our HTML and CSS files |

**Workflow:**

```text
HTML + CSS + Dockerfile
          |
          | docker build
          v
      Docker Image
          |
          | docker run
          v
    Docker Container
          |
          | docker tag + docker push
          v
       Docker Hub
          |
          | docker pull
          v
   Another local image
          |
          | docker run
          v
   Running website again
```

---

## 2. Check Docker installation

Open PowerShell on Windows or a terminal on Linux.

### Check Docker version

```bash
docker --version
```

Displays the installed Docker version.

### Display Docker system information

```bash
docker info
```

Displays information about the Docker client, server, containers, images, storage driver, and more.

### Test Docker

```bash
docker run hello-world
```

Downloads the `hello-world` image if it is not already available locally, creates a container, and runs it.

**Note:**
- On Windows, start Docker Desktop before running Docker commands.
- On Linux, the Docker Engine service must be running.
- If Docker is not installed, install Docker Desktop (Windows) or Docker Engine (Linux).

---

## 3. Create the project

Create a folder named `docker-web`.

### Windows PowerShell

```powershell
mkdir docker-web
cd docker-web
```

### Linux

```bash
mkdir docker-web
cd docker-web
```

Create these three files inside the folder:

```text
docker-web/
├── index.html
├── style.css
└── Dockerfile
```

You can create them in VS Code, or use a text editor.

---

## 4. Create the webpage

### File 1: `index.html`

Create a file named `index.html` and paste:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Docker Website</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>
    <div class="container">
        <h1>Hello from Docker!</h1>

        <p>
            My first website is running inside
            a Docker container.
        </p>

        <button>Explore Docker</button>
    </div>
</body>
</html>
```

**Purpose:** This is the webpage that Nginx will serve to the browser.

### File 2: `style.css`

Create a file named `style.css` and paste:

```css
body {
    background-color: #e8f4ff;
    font-family: Arial, sans-serif;
    text-align: center;
    padding-top: 100px;
}

.container {
    background: white;
    padding: 40px;
    margin: auto;
    width: 400px;
    border-radius: 12px;
}

h1 {
    color: #0875c9;
}

button {
    background: #0875c9;
    color: white;
    padding: 12px 20px;
    border: none;
    border-radius: 6px;
}
```

**Purpose:** Adds styling to the webpage.

---

## 5. Create the Dockerfile

Create a file named exactly `Dockerfile`.

**Important:** Do not name it `Dockerfile.txt`. It should have no file extension.

Paste:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

COPY style.css /usr/share/nginx/html/style.css

EXPOSE 80
```

### Explanation of each instruction

| Instruction | Meaning |
|---|---|
| `FROM nginx:alpine` | Uses the lightweight Nginx Alpine image as the base image |
| `COPY index.html ...` | Copies the webpage into Nginx's default web directory |
| `COPY style.css ...` | Copies the stylesheet into the same web directory |
| `EXPOSE 80` | Documents that the application uses port 80 inside the container |

### Other useful Dockerfile instructions

| Instruction | Meaning |
|---|---|
| `RUN` | Executes a command while building the image |
| `WORKDIR` | Sets the working directory inside the image |
| `CMD` | Specifies the default command when a container starts |
| `ENTRYPOINT` | Configures the main executable for the container |
| `ENV` | Sets environment variables |
| `ADD` | Copies files and can also extract local archives or retrieve URLs; prefer `COPY` for ordinary file copying |

**Remember:** Dockerfile instructions are not commands that you type directly into the terminal. Docker reads them during `docker build`.

---

## 6. Build the Docker image

Make sure the terminal is inside the `docker-web` directory, where the Dockerfile is located.

```bash
docker build -t my-web-app .
```

### Explanation

| Part | Meaning |
|---|---|
| `docker build` | Builds an image |
| `-t` | Assigns a name and optional tag to the image |
| `my-web-app` | Name of the image |
| `.` | Uses the current directory as the build context |

Docker reads the Dockerfile, obtains the base image if needed, copies the webpage files, and builds the new image.

### List available images

```bash
docker images
```

Displays images stored locally.

Example output:

```text
REPOSITORY    TAG       IMAGE ID       CREATED          SIZE
my-web-app    latest    abc123...      A few seconds    ...
```

**Important:** `docker build` creates an image. It does not start a container.

---

## 7. Run the container

```bash
docker run -d -p 8080:80 --name my-container my-web-app
```

### Explanation

| Part | Meaning |
|---|---|
| `docker run` | Creates and starts a container |
| `-d` | Runs in detached/background mode |
| `-p` | Publishes/maps a host port to a container port |
| `8080:80` | Host port 8080 maps to container port 80 |
| `--name` | Assigns a name to the container |
| `my-container` | Name of the new container |
| `my-web-app` | Image used to create the container |

### Open the website

Visit:

```text
http://localhost:8080
```

Your browser connects to port 8080 on your computer. Docker forwards the traffic to port 80 inside the container, where Nginx serves the webpage.

### Understand port mapping

```text
Browser
   |
   | http://localhost:8080
   v
Host machine: Port 8080
   |
   | Docker port mapping: 8080:80
   v
Container: Port 80
   |
   v
Nginx web server
   |
   v
index.html + style.css
```

**Important:** `EXPOSE 80` in the Dockerfile documents the container port. The `-p 8080:80` option actually publishes the port to the host.

---

## 8. Container management commands

### List running containers

```bash
docker ps
```

Displays only currently running containers.

### List all containers

```bash
docker ps -a
```

Displays running and stopped containers.

### Stop a container

```bash
docker stop my-container
```

Gracefully stops the running container.

### Start an existing stopped container

```bash
docker start my-container
```

Starts the existing container again.

### Restart a container

```bash
docker restart my-container
```

Restarts the container.

### View container logs

```bash
docker logs my-container
```

Displays logs produced by the container.

### Follow logs continuously

```bash
docker logs -f my-container
```

Streams new log output until you stop viewing it with `Ctrl+C`. This does not necessarily stop the container.

### Inspect container details

```bash
docker inspect my-container
```

Displays detailed configuration and state information.

### Execute a command inside a running container

```bash
docker exec -it my-container sh
```

Opens a shell inside the container. Type `exit` to leave the shell.

### Remove a stopped container

```bash
docker rm my-container
```

Removes the container. Stop it first if it is running.

### Force-remove a container

```bash
docker rm -f my-container
```

Stops and removes the container.

### Remove an image

```bash
docker rmi my-web-app
```

Removes the local image if it is not being used by an existing container.

---

## 9. Docker Hub: upload (PUSH) an image

Docker Hub is an online registry where Docker images can be stored and shared.

Website: <https://hub.docker.com/>

### Step 1: Create an account

Create a Docker Hub account and note your Docker Hub username.

In the commands below, replace `YOUR_USERNAME` with your actual username.

### Step 2: Login

```bash
docker login
```

Authenticates Docker with Docker Hub. Follow the browser or credential prompts.

### Step 3: Tag the image

```bash
docker tag my-web-app YOUR_USERNAME/my-web-app:v1
```

### Explanation

General format:

```text
docker tag SOURCE_IMAGE USERNAME/REPOSITORY:TAG
```

| Part | Meaning |
|---|---|
| `docker tag` | Adds another name/tag to an image |
| `my-web-app` | Existing local image |
| `YOUR_USERNAME` | Your Docker Hub username |
| `my-web-app` | Repository name |
| `v1` | Image version tag |

Tagging does not rebuild the image. It creates another reference to the same image.

### Step 4: Push the image

```bash
docker push YOUR_USERNAME/my-web-app:v1
```

Uploads the image to the Docker Hub repository.

### Step 5: Verify

Visit Docker Hub and open your repository to verify that the image tag `v1` is present.

---

## 10. Docker Hub: download (PULL) an image

Pulling downloads an image from a registry to your local machine.

### Step 1: Pull the image

```bash
docker pull YOUR_USERNAME/my-web-app:v1
```

Downloads the specified image and tag from Docker Hub.

### Step 2: Verify the image

```bash
docker images
```

You should see your repository and the `v1` tag.

### Step 3: Run the pulled image

If the original container is still running on port 8080, use port 8081:

```bash
docker run -d -p 8081:80 --name pulled-container YOUR_USERNAME/my-web-app:v1
```

Open:

```text
http://localhost:8081
```

The pulled image should serve the same webpage.

**Note:** If the image is already present locally, `docker pull` checks for and downloads any required updates. You can also test the workflow on another computer to demonstrate a real download from Docker Hub.

### PUSH vs PULL

| PUSH | PULL |
|---|---|
| Uploads an image | Downloads an image |
| Local machine → Registry | Registry → Local machine |
| `docker push` | `docker pull` |

---

## 11. Complete command sequence for revision

Run these commands in order, after creating the project files and Dockerfile.

### Build and run

```bash
# Build an image from the Dockerfile in the current directory
docker build -t my-web-app .

# List local images
docker images

# Create and start a container in detached mode
# Map host port 8080 to container port 80
docker run -d -p 8080:80 --name my-container my-web-app

# List running containers
docker ps

# List all containers, including stopped ones
docker ps -a

# View container logs
docker logs my-container

# Stop the container
docker stop my-container

# Start the existing container
docker start my-container
```

### Push to Docker Hub

Replace `YOUR_USERNAME` before running these commands.

```bash
# Login to Docker Hub
docker login

# Tag the local image for Docker Hub
docker tag my-web-app YOUR_USERNAME/my-web-app:v1

# Upload the image
docker push YOUR_USERNAME/my-web-app:v1
```

### Pull and run

```bash
# Download the image from Docker Hub
docker pull YOUR_USERNAME/my-web-app:v1

# Create and start a container using the downloaded image
docker run -d -p 8081:80 --name pulled-container YOUR_USERNAME/my-web-app:v1
```

Open `http://localhost:8081`.

---

## 12. Common errors and solutions

| Error | Possible reason | Solution |
|---|---|---|
| Cannot connect to Docker daemon | Docker service is not running | Start Docker Desktop or Docker Engine |
| Cannot find Dockerfile | Wrong directory or filename | Move into the project directory and check the filename |
| Port is already allocated | Another process uses that host port | Use another host port, such as `8082:80` |
| Container name already in use | A container with that name already exists | Remove or rename the old container |
| Push access denied | Wrong username, authentication, or repository permissions | Login again and verify the image name |
| Image not found | Incorrect image name or tag | Check using `docker images` |
| Website does not open | Container stopped or incorrect port mapping | Check `docker ps` and `docker logs` |

### Useful troubleshooting commands

```bash
# Check running containers
docker ps

# Check all containers
docker ps -a

# Check local images
docker images

# Check container logs
docker logs my-container

# Inspect container configuration
docker inspect my-container
```

---

## 13. Important viva questions

**1. What is Docker?**  
Docker is a platform used to build, package, distribute, and run applications in containers.

**2. What is containerization?**  
Containerization packages an application and its required dependencies into an isolated environment.

**3. What is a Docker image?**  
A read-only template used to create containers.

**4. What is a Docker container?**  
An isolated instance of a Docker image.

**5. What is a Dockerfile?**  
A text file containing instructions used by Docker to build an image.

**6. What is Docker Hub?**  
An online registry used to store and share Docker images.

**7. What is Nginx?**  
A web server used here to serve the HTML and CSS files.

**8. What does `FROM` do?**  
Specifies the base image used to build a new image.

**9. What does `COPY` do?**  
Copies files or directories from the build context into the image.

**10. What does `RUN` do?**  
Executes commands during image building.

**11. What does `CMD` do?**  
Specifies the default command executed when a container starts. It can be overridden when starting a container.

**12. What does `EXPOSE` do?**  
Documents the port the application listens on inside the container. It does not publish the port by itself.

**13. What does `-d` mean?**  
Runs a container in detached mode, in the background.

**14. What does `-p 8080:80` mean?**  
Maps port 8080 on the host machine to port 80 inside the container.

**15. Difference between `docker build` and `docker run`?**  
`docker build` creates an image. `docker run` creates and starts a container from an image.

**16. Difference between `docker stop` and `docker rm`?**  
`docker stop` stops a container. `docker rm` removes a stopped container.

**17. Difference between `docker push` and `docker pull`?**  
`docker push` uploads an image to a registry. `docker pull` downloads an image from a registry.

**18. Difference between `docker ps` and `docker ps -a`?**  
`docker ps` lists running containers. `docker ps -a` lists all containers.

**19. What is a Docker tag?**  
A label used to identify a particular image version, such as `v1` or `latest`.

**20. Can multiple containers be created from one image?**  
Yes. Multiple containers can be created from the same image.

---

## 14. Important distinctions to remember

| Concept | Explanation |
|---|---|
| Image vs Container | Image is a template; container is an instance |
| Dockerfile vs Image | Dockerfile contains build instructions; image is the build output |
| Build vs Run | Build creates an image; run creates and starts a container |
| Stop vs Remove | Stop halts a container; remove deletes it |
| EXPOSE vs `-p` | EXPOSE documents a port; `-p` publishes/maps it |
| PUSH vs PULL | Push uploads; pull downloads |
| `RUN` vs `CMD` | RUN executes during build; CMD specifies the default runtime command |

---

## 15. Final practical checklist

- [ ] Verify Docker installation.
- [ ] Create the `docker-web` folder.
- [ ] Create `index.html`.
- [ ] Create `style.css`.
- [ ] Create the `Dockerfile`.
- [ ] Build the image.
- [ ] Verify the image using `docker images`.
- [ ] Run the container.
- [ ] Open the webpage at `http://localhost:8080`.
- [ ] Inspect containers using `docker ps` and `docker ps -a`.
- [ ] Stop and restart the container.
- [ ] Login to Docker Hub.
- [ ] Tag the image.
- [ ] Push the image to Docker Hub.
- [ ] Pull the image.
- [ ] Run the pulled image on port 8081.

**Exam tip:** Practise the complete workflow at least once without looking at the notes. Understanding the purpose of each command is more useful than memorizing commands blindly.

---

## Official documentation

- Docker Get Started: <https://docs.docker.com/get-started/>
- Docker CLI reference: <https://docs.docker.com/reference/cli/docker/>
- Dockerfile reference: <https://docs.docker.com/reference/dockerfile/>
- Docker Hub: <https://hub.docker.com/>
