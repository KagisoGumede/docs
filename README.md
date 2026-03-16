# 🐳 Docker Installation Guide
### Installing Docker Engine inside Ubuntu on WSL (Windows)

---

## Overview

This guide walks you through installing Docker Engine directly inside Ubuntu running on **Windows Subsystem for Linux (WSL2)**, without needing Docker Desktop. This approach works on any Windows PC regardless of processor architecture.

---

## Prerequisites

- Windows 10 (version 1903+) or Windows 11
- WSL 2 installed and configured
- Ubuntu installed inside WSL 2

---

## Step 1 — Remove Old/Broken Docker Repository

Clean up any previous failed Docker repository entries:

```bash
sudo rm /etc/apt/sources.list.d/docker.list
```

---

## Step 2 — Install Required Packages

Install the necessary certificate and download tools:

```bash
sudo apt-get install -y ca-certificates curl
```

---

## Step 3 — Add Docker's Official GPG Key

Download and save Docker's GPG key for package verification:

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
```

```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

---

## Step 4 — Add Docker Repository

Add the official Docker package repository to Ubuntu's sources:

```bash
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu noble stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

---

## Step 5 — Update Package List

Refresh the package list to include Docker packages:

```bash
sudo apt-get update
```

---

## Step 6 — Install Docker Engine

Install Docker and its required components. Type `Y` and press Enter when prompted:

```bash
sudo apt-get install -y docker-ce docker-ce-cli containerd.io
```

---

## Step 7 — Start Docker Service

Start the Docker service inside Ubuntu:

```bash
sudo service docker start
```

---

## Step 8 — Test Docker Installation

Run the hello-world test container to confirm Docker is working:

```bash
sudo docker run hello-world
```

✅ If you see **"Hello from Docker!"** — installation is complete!

---

## ⚠️ Important Tips

- Every time you open Ubuntu, run: `sudo service docker start`
- To paste in the terminal: **right-click** in the black window
- Nothing shows when typing a password — that is **normal!**
- To cancel a stuck command: press **Ctrl + C**

---

## 📋 Useful Docker Commands

| Command | Description |
|---|---|
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker images` | List downloaded images |
| `docker pull <image>` | Download an image |
| `docker stop <name>` | Stop a container |
| `docker rm <name>` | Remove a container |
| `docker logs <name>` | View container logs |

---

*Docker WSL Setup Guide — Prepared with Claude AI*
