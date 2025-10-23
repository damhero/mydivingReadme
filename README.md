# 🌊 MyDiving

**MyDiving** is a full-stack web application created for diving enthusiasts — a father and son — to showcase underwater photography, dive trip galleries, and publications.  
It combines a modern **React + Spring Boot** stack with Dockerized deployment and HTTPS support via Nginx.

---

## 🚀 Overview

MyDiving consists of three main components:

- **Frontend (React + Vite + Tailwind CSS)** — fast, responsive UI with galleries, “About Us”, “Partners”, “Photography” and “Contact” sections.  
- **Backend (Spring Boot + JPA + MySQL)** — REST API for galleries, images, authentication, and content management.  
- **Reverse proxy (NGINX)** — handles HTTPS, proxying between frontend and backend, PDF.js worker routing, and SPA fallback for client-side routing.

---

## ✨ Features

### 🌐 Frontend
- Built with **React + Vite**
- Styled using **Tailwind CSS**
- Fully responsive layout (mobile-first)
- **Dynamic photo galleries** with lightbox support
- **PDF viewer** powered by PDF.js with custom worker
- **Multilingual interface** (i18next)
- Pages:
  - Home
  - About
  - Partners
  - Photography
  - Contact
- Social media links (Instagram, YouTube)
- Proper SPA routing — works on refresh

### ⚙️ Backend
- **Spring Boot 3** with **Java 21**
- **Spring Security** for admin authentication
- **Spring Data JPA (Hibernate)** for database access
- REST API endpoints:
  - `/api/galleries`
  - `/api/images`
  - `/api/auth`
- Image uploads and thumbnail generation
- **Reorderable galleries** — drag & drop support in admin panel
- Automatic sorting of images by `display_order`

### 🐳 Infrastructure
- Fully containerized setup via **Docker Compose**
- **NGINX** reverse proxy with SSL
- **MySQL 8** as persistent database
- **HTTPS** on `mydiving.pl` and `www.mydiving.pl`
- Proper MIME type handling for `pdf.worker.min.mjs`
- Simple production rebuild:  
  ```bash
  docker compose -f docker-compose.prod.yml up -d --build
