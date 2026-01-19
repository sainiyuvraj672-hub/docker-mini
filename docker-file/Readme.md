# 🚀 Dockerized Apache Web Server (Red Hat UBI 9)

This project demonstrates how to build, run, and deploy a **containerized Apache web server** using **Docker** and **Red Hat Universal Base Image 9 (UBI 9)**.
The Docker image serves a custom HTML page, follows **security best practices**, and is pushed to **Docker Hub** for cloud-based reuse.

---

## 📌 Project Overview

* Base Image: **redhat/ubi9**
* Web Server: **Apache (httpd)**
* Port Used: **8080 (non-root port)**
* Runs as: **apache user (non-root)**
* Platform: **Docker**
* Registry: **Docker Hub**

This project covers the **complete Docker image lifecycle**:

> Build → Run → Test → Push → Pull → Run from Cloud

---

## 📂 Project Structure

```
my-docker-image/
├── Dockerfile
├── index.html
└── 1   # Backup Dockerfile
```

---

## 🧠 Key Concepts Used

* Writing a custom Dockerfile
* Installing packages using `yum`
* Apache configuration inside containers
* Running containers as a non-root user
* Port mapping (host ↔ container)
* Docker image tagging
* Pushing & pulling images from Docker Hub

---

## 📄 index.html

This file contains the static web content served by Apache.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My First Docker Web Page</title>
</head>
<body>
  <h1>🚀 Hello from my Docker container!</h1>
  <p>This web page is being served by Apache inside a Docker container.</p>
</body>
</html>
```

---

## 🐳 Dockerfile Explanation

### 1️⃣ Base Image

```dockerfile
FROM redhat/ubi9
```

Uses Red Hat UBI 9 — a stable, enterprise-ready Linux base image.

---

### 2️⃣ Metadata

```dockerfile
LABEL maintainer=Yuvraj
```

Adds maintainer information to the image.

---

### 3️⃣ Install Apache

```dockerfile
RUN yum install -y httpd && \
    yum clean all && \
    rm -rf /var/cache/yum
```

* Installs Apache
* Cleans package cache to reduce image size

---

### 4️⃣ Change Apache Port

```dockerfile
RUN sed -i 's/Listen 80/Listen 8080/g' /etc/httpd/conf/httpd.conf
```

Apache is configured to run on **port 8080** so it can operate without root privileges.

---

### 5️⃣ Copy Website Files

```dockerfile
COPY index.html /var/www/html/index.html
```

Copies the custom HTML page into Apache's web directory.

---

### 6️⃣ Fix Permissions

```dockerfile
RUN chown -R apache:apache /var/www/html /var/log/httpd/ /run/httpd/ && \
    chmod -R 755 /var/www/html /var/log/httpd/ /run/httpd
```

Ensures Apache has proper permissions to read, write, and run.

---

### 7️⃣ Expose Port

```dockerfile
EXPOSE 8080
```

Documents the port used by the container.

---

### 8️⃣ Volume Declaration

```dockerfile
VOLUME /var/www/html
```

Allows persistent or externally mounted web content.

---

### 9️⃣ Run as Non-Root User

```dockerfile
USER apache
```

Improves container security by avoiding root execution.

---

### 🔟 Start Apache

```dockerfile
CMD ["/usr/sbin/httpd", "-D", "FOREGROUND"]
```

Runs Apache in the foreground so the container stays alive.

---

## 🏗️ Build the Image

```bash
docker build -t yuvraj6725/my-final-website:v1 .
```

---

## ▶️ Run the Container

```bash
docker run -d --name final-test -p 9095:8080 yuvraj6725/my-final-website:v1
```

Access the website:

```bash
curl localhost:9095
```

---

## ☁️ Push Image to Docker Hub

```bash
docker push yuvraj6725/my-final-website:v1
```

Docker Hub Repository:

```
yuvraj6725/my-final-website:v1
```

---

## 🌍 Pull & Run from Cloud

```bash
docker run -d --name from-the-cloud -p 9099:8080 yuvraj6725/my-final-website:v1
```

Verify:

```bash
curl localhost:9099
```

---

## ✅ Output

The Apache server successfully serves the custom HTML page from a Docker image pulled directly from Docker Hub.

---

## 🧪 Tested On

* Docker Engine (Linux)
* Red Hat UBI 9

---

## 🎯 Learning Outcomes

* Understood Docker image lifecycle
* Learned Apache configuration inside containers
* Implemented non-root container security
* Gained hands-on experience with Docker Hub

---

## 📌 Author

**Yuvraj**
Docker & DevOps Learner 🚀

---
