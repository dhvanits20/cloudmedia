# For-Papa — Full-Stack Memory & Media Platform

A containerized full-stack web application built with **FastAPI**, **MongoDB (Motor)**, **React**, **Tailwind CSS**, and **Cloudinary**, featuring secure authentication and cloud media management.

## Tech Stack
- **Backend:** FastAPI, Uvicorn, Motor (Async MongoDB), Pydantic, JWT (`python-jose`), Bcrypt (`passlib`), Cloudinary
- **Frontend:** React, Vite, Tailwind CSS
- **Deployment:** Docker, Docker Compose, Nginx, Render (`render.yaml`), Vercel (`https://for-papa.vercel.app`)

## Features
- Secure user authentication and password hashing (JWT + Bcrypt)
- Asynchronous REST API backed by MongoDB
- Media upload and delivery via Cloudinary
- Containerized multi-service setup with `docker-compose.yml`