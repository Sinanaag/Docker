<div align="center">

# 🐳 Docker Fundamentals

### A hands-on learning journey on the road to Platform Engineering

![Docker](https://img.shields.io/badge/Docker-Desktop-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Containers-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Alpine](https://img.shields.io/badge/Alpine-Linux-0D597F?style=for-the-badge&logo=alpinelinux&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Containers-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Status](https://img.shields.io/badge/Status-Learning%20in%20Progress-orange?style=for-the-badge)

**Environment:** Windows 11 · Windows PowerShell 5.1 · Docker Desktop (Linux containers)

</div>

---

## 📚 Table of Contents

1. [About](#-about)
2. [Docker Fundamentals](#-1-docker-fundamentals)
3. [Running Nginx Containers](#-2-running-nginx-containers)
4. [Custom Docker Image](#-3-creating-a-custom-docker-image)
5. [Image Layers & Build Cache](#-4-image-layers--build-cache)
6. [Volumes & Persistent Data](#-5-volumes--persistent-data)
7. [Docker Networking](#-6-docker-networking)
8. [Container-to-Container HTTP](#-7-container-to-container-http)
9. [Container Management](#-8-basic-container-management)
10. [Command Cheat Sheet](#-9-docker-command-cheat-sheet)
11. [Key Learnings](#-10-key-learnings)
12. [Progress & Roadmap](#-11-progress--roadmap)

---

## 🎯 About

This repository documents my hands-on journey learning Docker as part of my **Platform Engineering roadmap**.

I learn step by step through practical experiments: how containers work, how applications are packaged, and how containerized services communicate and persist data.

> **Goal:** Build practical Docker knowledge as a foundation for Platform Engineering and eventually AI Infrastructure Engineering.

---

## 🧱 1. Docker Fundamentals

Docker is a platform used to **package, run, and manage applications in containers**. It makes application environments more consistent across development, testing, and deployment.

| Concept | Description |
|---|---|
| 🐳 **Docker** | Platform for building and running containers |
| 📦 **Docker Image** | Package or blueprint used to create containers |
| 🏃 **Docker Container** | Running or stopped instance of an image |
| 📝 **Dockerfile** | Instructions used to build a Docker image |
| ⚙️ **Docker Engine** | Core service that builds and runs containers |
| 🖥️ **Docker Desktop** | Desktop app providing Docker on Windows and macOS |

### Image vs. Container

```mermaid
flowchart LR
    I[("📦 Image<br/>(blueprint)")] --> C1["🏃 Container 1"]
    I --> C2["🏃 Container 2"]
    I --> C3["🏃 Container 3"]
```

- An **image** is a reusable package.
- A **container** is an instance created from that image.
- One image can create **multiple containers**.

---

## 🌐 2. Running Nginx Containers

I started multiple Nginx containers and reached them through different host ports.

```powershell
docker run -d --name web1 -p 8080:80 nginx
docker run -d --name web2 -p 9090:80 nginx
docker ps
```

### Port Mapping

```text
HOST_PORT : CONTAINER_PORT
   8080   :      80
```

Port **8080** on my computer forwards traffic to port **80** inside the container.

```mermaid
flowchart LR
    B["🌍 Browser"] -->|localhost:8080| W1["web1 : 80"]
    B -->|localhost:9090| W2["web2 : 80"]
```

**Learned:** detached mode (`-d`) · naming containers (`--name`) · port mapping (`-p`) · listing containers (`docker ps`) · many containers from one image.

---

## 🔨 3. Creating a Custom Docker Image

I built a simple HTML website and packaged it with Nginx.

```text
docker-lab/
├── Dockerfile
└── index.html
```

**Dockerfile**

```dockerfile
FROM nginx:latest
COPY index.html /usr/share/nginx/html/index.html
```

**Build and run**

```powershell
docker build -t mywebsite:v1 .
docker run -d --name mysite -p 8081:80 mywebsite:v1
```

🔗 Open: <http://localhost:8081>

The full files are in [`docker-lab/`](docker-lab/).

**Learned:** Dockerfile instructions · base images · copying files into an image · building and tagging images · running containers from custom images.

---

## 🧅 4. Image Layers & Build Cache

Docker builds images in **layers**.

```text
┌──────────────────────────────────────┐
│ Layer 2: COPY index.html ...         │  ← my website file
├──────────────────────────────────────┤
│ Layer 1: FROM nginx:latest           │  ← base image (OS + web server)
└──────────────────────────────────────┘
```

Docker reuses **cached** results when the instructions and inputs have not changed, which makes rebuilds fast.

**Learned:** image layers · build cache · reusing unchanged results · rebuilding after file changes.

---

## 💾 5. Volumes & Persistent Data

Experiment: can data survive when a container is deleted?

```powershell
# 1. Create a volume
docker volume create mydata

# 2. First container writes a file
docker run -it --name data1 -v mydata:/data ubuntu bash
```

```bash
echo "Platform Engineering" > /data/notes.txt
cat /data/notes.txt
exit
```

```powershell
# 3. Delete the first container
docker rm data1

# 4. Second container, same volume
docker run -it --name data2 -v mydata:/data ubuntu bash
```

```bash
cat /data/notes.txt
# Platform Engineering   ✅ data survived!
```

```mermaid
flowchart LR
    D1["data1 🗑️ deleted"] -.-> V[("💾 mydata volume")]
    V --> D2["data2 ✅ same data"]
```

> 💡 **Key takeaway:** A volume keeps data after a container is removed. **A volume is not a backup by itself.**

---

## 🔗 6. Docker Networking

I created a custom network and tested container-to-container communication.

```powershell
docker network create labnet
docker run -d --name server --network labnet nginx
docker run --rm --network labnet alpine ping -c 4 server
```

**Result**

```text
PING server (172.18.0.2)
4 packets transmitted, 4 packets received, 0% packet loss
```

```mermaid
flowchart LR
    subgraph labnet ["🔗 labnet (user-defined network)"]
        A["alpine client"] -->|"ping server"| S["nginx server<br/>172.18.0.2"]
    end
```

> 💡 **Key takeaway:** Containers on the same user-defined network can reach each other **by container name**, with no published port needed.

**Learned:** Docker networks · name resolution · Alpine as a lightweight image · troubleshooting with `ping`.

---

## 📡 7. Container-to-Container HTTP

`ping` proved the containers can reach each other. Next I tested whether the **application** actually answers, then built my own Python backend.

### Inspect the network

```powershell
docker network inspect labnet
```

| Property | Value |
|---|---|
| Driver | `bridge` |
| Subnet | `172.18.0.0/16` |
| Gateway | `172.18.0.1` |
| Nginx container IP | `172.18.0.2` |

### Send an HTTP request to Nginx

```powershell
docker run --rm --network labnet curlimages/curl http://server
```

✅ Nginx returned its welcome HTML page.

| Test | Protocol | What it proves |
|---|---|---|
| `ping` | ICMP | The container is reachable on the network |
| `curl` | HTTP | The web service is running and responding |

### Build a Python backend

[`backend.py`](networking-lab/backend.py) is a basic Python HTTP server. It listens on port `5000` and answers GET requests with status `200`.

**Dockerfile.backend**

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY backend.py .
EXPOSE 5000
CMD ["python", "backend.py"]
```

| Instruction | Purpose |
|---|---|
| `FROM` | Select a base image |
| `WORKDIR` | Set the working directory |
| `COPY` | Copy application code into the image |
| `EXPOSE` | Document the listening port (does not publish it) |
| `CMD` | Define the container's startup command |

### Build, run and test it

Run from the [`networking-lab/`](networking-lab/) folder:

```powershell
docker build -t mybackend:v1 -f Dockerfile.backend .
docker run -d --name backend --network labnet mybackend:v1
docker ps
docker run --rm --network labnet curlimages/curl http://backend:5000
```

```text
Hello! Backend container is working.
```

### Architecture

```mermaid
flowchart LR
    subgraph labnet ["🔗 labnet (bridge network)"]
        C["curl client<br/>(temporary)"] -->|"http://server"| N["Nginx<br/>name: server<br/>port 80"]
        C -->|"http://backend:5000"| P["Python backend<br/>name: backend<br/>port 5000"]
    end
```

> 💡 **Key takeaway:** Docker's internal DNS turns container names into IP addresses, so services on the same network can call each other over HTTP **without publishing ports to the host**.

**Learned:** bridge networking · internal DNS · HTTP request and response · ICMP vs. HTTP checks · internal vs. published ports · building a backend image.

---

## 🔄 8. Basic Container Management

| Action | Command |
|---|---|
| List running containers | `docker ps` |
| Stop a container | `docker stop mysite` |
| Start a stopped container | `docker start mysite` |
| Remove a container | `docker rm mysite` |

```mermaid
stateDiagram-v2
    [*] --> Running: docker run
    Running --> Stopped: docker stop
    Stopped --> Running: docker start
    Stopped --> [*]: docker rm
```

**Learned:** container lifecycle · stopping vs. deleting · reusing stopped containers · replacing containers when versions change.

---

## 📋 9. Docker Command Cheat Sheet

Basic commands in one place. ✅ = used in my labs · 🆕 = still to practise

### 📦 Images

| Command | What it does | |
|---|---|:-:|
| `docker build -t mywebsite:v1 .` | Build an image from a Dockerfile | ✅ |
| `docker pull nginx` | Download an image | 🆕 |
| `docker images` | List images on my computer | 🆕 |
| `docker history nginx` | Show the layers of an image | 🆕 |
| `docker rmi mywebsite:v1` | Delete an image | 🆕 |

### 🏃 Containers

| Command | What it does | |
|---|---|:-:|
| `docker run -d --name web1 -p 8080:80 nginx` | Create and start a container | ✅ |
| `docker ps` | List running containers | ✅ |
| `docker ps -a` | List all containers, including stopped ones | 🆕 |
| `docker stop web1` | Stop a container | ✅ |
| `docker start web1` | Start a stopped container | ✅ |
| `docker restart web1` | Stop and start again | 🆕 |
| `docker rm web1` | Delete a stopped container | ✅ |
| `docker rm -f web1` | Force-delete a running container | 🆕 |

### 🔍 Look Inside a Container

| Command | What it does | |
|---|---|:-:|
| `docker logs web1` | Show container output | 🆕 |
| `docker logs -f web1` | Follow the output live (`Ctrl+C` to exit) | 🆕 |
| `docker exec -it web1 bash` | Open a shell in a running container | 🆕 |
| `docker inspect web1` | Show full details as JSON | 🆕 |
| `docker stats` | Show live CPU and memory use | 🆕 |

### 💾 Volumes

| Command | What it does | |
|---|---|:-:|
| `docker volume create mydata` | Create a volume | ✅ |
| `docker volume ls` | List volumes | 🆕 |
| `docker volume inspect mydata` | Show volume details | 🆕 |
| `docker volume rm mydata` | Delete a volume **and its data** | 🆕 |

### 🔗 Networks

| Command | What it does | |
|---|---|:-:|
| `docker network create labnet` | Create a network | ✅ |
| `docker network inspect labnet` | Show network details | ✅ |
| `docker network ls` | List networks | 🆕 |
| `docker network rm labnet` | Delete a network | 🆕 |

### 🧹 Info & Cleanup

| Command | What it does | |
|---|---|:-:|
| `docker --version` | Show the Docker version | 🆕 |
| `docker system df` | Show disk space used by Docker | 🆕 |
| `docker container prune` | Delete **all** stopped containers | 🆕 |
| `docker image prune` | Delete untagged, unused images | 🆕 |

> ⚠️ `rm`, `rmi` and `prune` delete things permanently. Check with `docker ps -a` first.

### 🚩 Common `docker run` Options

| Option | Meaning |
|---|---|
| `-d` | Run in the background |
| `-it` | Interactive terminal |
| `--name web1` | Give the container a name |
| `-p 8080:80` | Map a host port to a container port |
| `-v mydata:/data` | Mount a volume |
| `--network labnet` | Connect to a network |
| `--rm` | Delete the container when it exits |

---

## 🧠 10. Key Learnings

- 📦 Docker packages applications into reusable **images**.
- 🔒 Containers give **isolated** application environments.
- 📝 Dockerfiles **automate** image creation.
- 🔌 Port mapping exposes container apps to the **host**.
- ⚡ Build cache **speeds up** image builds.
- 💾 Volumes **persist** data beyond container lifetimes.
- 🔗 Docker networks let containers **talk to each other**.
- 📡 `ping` checks reachability; `curl` checks that the **service** works.
- ♻️ Containers are replaceable; **data should be stored persistently**.

---

## 🚀 11. Progress & Roadmap

### ✅ Completed

- [x] Docker basics
- [x] Images and containers
- [x] Container lifecycle
- [x] Port mapping
- [x] Dockerfiles
- [x] Custom image building
- [x] Image layers and caching
- [x] Named volumes and persistence
- [x] User-defined networking
- [x] Basic connectivity testing
- [x] HTTP communication between containers
- [x] Custom Python backend container

### 🔜 Next Up

- [ ] Docker Compose 👈 next
- [ ] Environment variables and configuration
- [ ] Container logs and troubleshooting
- [ ] Docker image optimization
- [ ] Production Docker best practices
- [ ] Kubernetes fundamentals
- [ ] Helm
- [ ] Amazon EKS
- [ ] CI/CD
- [ ] GitOps
- [ ] Platform Engineering

```mermaid
flowchart LR
    A["🐳 Docker"] --> B["🧩 Compose"] --> C["☸️ Kubernetes"] --> D["⛵ Helm"] --> E["☁️ EKS"] --> F["🔁 CI/CD & GitOps"] --> G["🏗️ Platform Engineering"]
```

---

<div align="center">

⭐ This repository will keep growing as I complete more labs and projects.

</div>
