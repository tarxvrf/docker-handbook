# 🐳 Docker Cheat Sheet for Fullstack Developer

> Dokumentasi lengkap perintah Docker untuk kebutuhan Fullstack Developer (Next.js, React, Express.js, NestJS, PostgreSQL, MySQL, Redis, MongoDB, Nginx, dll.)

---

# Daftar Isi

- Apa itu Docker
- Arsitektur Docker
- Instalasi
- Docker CLI
- Docker Image
- Docker Container
- Docker Volume
- Docker Network
- Docker Compose
- Docker Logs
- Docker Exec
- Docker Build
- Docker Push & Pull
- Docker Cleanup
- Docker Best Practice
- Docker Debugging
- Docker Tips

---

# Apa itu Docker?

Docker adalah platform untuk membuat, menjalankan, dan mendistribusikan aplikasi menggunakan Container.

Tanpa Docker

```
Laptop A
├── NodeJS 18
├── PostgreSQL 16
├── Redis 7
└── Ubuntu

Laptop B
├── NodeJS 20
├── PostgreSQL 15
├── Redis 6
└── Windows

=> Error karena environment berbeda
```

Dengan Docker

```
Docker Image
        │
        ▼
Docker Container
        │
        ▼
Semua environment sama
```

---

# Docker Architecture

```
Docker Client
      │
      ▼
Docker Engine
      │
      ├── Images
      ├── Containers
      ├── Networks
      └── Volumes
```

---

# Cek Instalasi

## Versi Docker

```bash
docker --version
```

Contoh

```
Docker version 28.x.x
```

---

## Versi Docker Compose

```bash
docker compose version
```

---

## Informasi Docker

```bash
docker info
```

---

# Docker Images

## Melihat Image

```bash
docker images
```

atau

```bash
docker image ls
```

Output

```
REPOSITORY    TAG      IMAGE ID
node          20       xxxxx
postgres      17       xxxxx
redis         latest   xxxxx
```

---

## Download Image

```bash
docker pull node
```

Versi tertentu

```bash
docker pull node:20
```

Contoh

```bash
docker pull postgres:17
docker pull mysql:8
docker pull redis
docker pull nginx
```

---

## Menghapus Image

```bash
docker rmi IMAGE_ID
```

atau

```bash
docker rmi node
```

Paksa

```bash
docker rmi -f IMAGE_ID
```

---

# Docker Build

Build Dockerfile

```bash
docker build -t backend .
```

Memberikan versi

```bash
docker build -t backend:v1 .
```

Tanpa cache

```bash
docker build --no-cache -t backend .
```

Build menggunakan Dockerfile tertentu

```bash
docker build -f Dockerfile.dev -t backend .
```

---

# Docker Container

## Menjalankan Container

```bash
docker run nginx
```

Background

```bash
docker run -d nginx
```

Nama container

```bash
docker run --name backend nginx
```

Port

```bash
docker run -p 3000:3000 backend
```

Volume

```bash
docker run -v $(pwd):/app backend
```

Environment Variable

```bash
docker run -e NODE_ENV=production backend
```

Restart otomatis

```bash
docker run --restart unless-stopped backend
```

---

# Melihat Container

Container aktif

```bash
docker ps
```

Semua container

```bash
docker ps -a
```

---

# Stop Container

```bash
docker stop backend
```

---

# Start Container

```bash
docker start backend
```

---

# Restart Container

```bash
docker restart backend
```

---

# Pause Container

```bash
docker pause backend
```

Resume

```bash
docker unpause backend
```

---

# Menghapus Container

```bash
docker rm backend
```

Paksa

```bash
docker rm -f backend
```

---

# Masuk ke Container

Linux

```bash
docker exec -it backend bash
```

Jika bash tidak tersedia

```bash
docker exec -it backend sh
```

---

# Melihat Resource

```bash
docker stats
```

Output

```
CPU
RAM
NETWORK
DISK
```

---

# Logs

Melihat log

```bash
docker logs backend
```

Realtime

```bash
docker logs -f backend
```

100 baris terakhir

```bash
docker logs --tail=100 backend
```

---

# Docker Inspect

Container

```bash
docker inspect backend
```

Image

```bash
docker inspect postgres
```

---

# Copy File

Host → Container

```bash
docker cp test.txt backend:/app
```

Container → Host

```bash
docker cp backend:/app/log.txt .
```

---

# Docker Volume

Melihat volume

```bash
docker volume ls
```

Membuat volume

```bash
docker volume create postgres_data
```

Inspect

```bash
docker volume inspect postgres_data
```

Menghapus

```bash
docker volume rm postgres_data
```

---

# Docker Network

Melihat network

```bash
docker network ls
```

Membuat

```bash
docker network create backend-network
```

Inspect

```bash
docker network inspect backend-network
```

Menghapus

```bash
docker network rm backend-network
```

---

# Docker Compose

## Menjalankan

```bash
docker compose up
```

Background

```bash
docker compose up -d
```

Build ulang

```bash
docker compose up --build
```

---

## Stop

```bash
docker compose stop
```

---

## Restart

```bash
docker compose restart
```

---

## Shutdown

```bash
docker compose down
```

Sekaligus menghapus volume

```bash
docker compose down -v
```

---

## Logs

```bash
docker compose logs
```

Realtime

```bash
docker compose logs -f
```

---

## Melihat Service

```bash
docker compose ps
```

---

## Masuk ke Service

```bash
docker compose exec backend bash
```

---

## Build

```bash
docker compose build
```

Tanpa cache

```bash
docker compose build --no-cache
```

---

# Docker System

Informasi penggunaan disk

```bash
docker system df
```

Cleanup

```bash
docker system prune
```

Cleanup semua

```bash
docker system prune -a
```

Cleanup termasuk volume

```bash
docker system prune -a --volumes
```

---

# Login Docker Hub

```bash
docker login
```

Logout

```bash
docker logout
```

---

# Push Image

Tag

```bash
docker tag backend username/backend:v1
```

Push

```bash
docker push username/backend:v1
```

---

# Save Image

```bash
docker save backend > backend.tar
```

Load kembali

```bash
docker load < backend.tar
```

---

# Docker Debugging

Masuk ke container

```bash
docker exec -it backend bash
```

Lihat environment

```bash
env
```

Lihat folder

```bash
ls
```

Lihat proses

```bash
ps aux
```

Ping

```bash
ping google.com
```

---

# Docker Cleanup

Hapus container mati

```bash
docker container prune
```

Hapus image tidak digunakan

```bash
docker image prune
```

Hapus volume

```bash
docker volume prune
```

Hapus network

```bash
docker network prune
```

Hapus semua

```bash
docker system prune -a
```

---

# Best Practice

✅ Gunakan Docker Compose

✅ Gunakan .env

✅ Jangan gunakan latest pada production

✅ Gunakan Multi Stage Build

✅ Gunakan Volume untuk Database

✅ Gunakan Network sendiri

✅ Jangan jalankan aplikasi sebagai root

---

# Workflow Development

```
Clone Project
      │
      ▼
docker compose up -d
      │
      ▼
docker compose logs -f
      │
      ▼
Coding
      │
      ▼
docker compose restart backend
      │
      ▼
Testing
      │
      ▼
docker compose down
```

---

# Cheat Sheet

| Perintah | Fungsi |
|----------|---------|
| docker ps | Container aktif |
| docker ps -a | Semua container |
| docker images | Semua image |
| docker build | Build image |
| docker run | Menjalankan container |
| docker stop | Stop container |
| docker start | Start container |
| docker restart | Restart container |
| docker logs | Melihat log |
| docker exec | Masuk container |
| docker inspect | Detail container |
| docker stats | Monitoring resource |
| docker volume ls | List volume |
| docker network ls | List network |
| docker compose up -d | Menjalankan project |
| docker compose down | Stop project |
| docker compose logs -f | Log realtime |
| docker compose exec | Masuk service |
| docker system prune -a | Bersihkan Docker |

---

# Perintah yang Paling Sering Dipakai

```bash
docker compose up -d

docker compose down

docker compose up --build

docker compose logs -f

docker compose ps

docker compose exec backend bash

docker ps

docker images

docker build -t app .

docker restart backend

docker stats

docker system prune -a
```

---

# Penutup

Dokumentasi ini dibuat sebagai referensi cepat saat mengembangkan aplikasi Fullstack menggunakan Docker, Docker Compose, dan layanan pendukung seperti PostgreSQL, Redis, MongoDB, serta Nginx.