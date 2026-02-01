# 🐾 PawPal – Plataforma de Adopciones con Microservicios

## 📌 Descripción General

**PawPal** es una plataforma web de adopción de animales diseñada bajo una **arquitectura de microservicios**, cuyo objetivo es gestionar de forma desacoplada y escalable el proceso completo de adopción: desde la publicación de animales, la creación de solicitudes, la gestión de usuarios por rol, hasta las notificaciones y el seguimiento post-adopción.

El sistema separa claramente responsabilidades entre backend y frontend, permitiendo la comunicación entre servicios mediante **APIs REST** y garantizando mantenibilidad y extensibilidad.

---

## 🧠 Arquitectura del Sistema

La plataforma está compuesta por múltiples microservicios desarrollados en **Node.js + Express**, que se comunican de manera síncrona vía HTTP:

### Microservicios Backend

* **Usuarios**: autenticación, registro, gestión de roles (administrador, rescatista, adoptante) y control de estado.
* **Animales**: CRUD completo de animales disponibles para adopción.
* **Solicitudes / Adopciones**: orquestador del flujo de adopción entre usuarios y animales.
* **Notificaciones**: envío y consulta de notificaciones según eventos del sistema.
* **Seguimiento**: control del estado post-adopción y registro de comentarios.

**Persistencia:** MySQL
**Logging:** Morgan
**Comunicación:** REST (Axios / cURL)

---

## 🎨 Frontend

El frontend está desarrollado en **PHP** como capa de presentación, actuando como **cliente de los microservicios**.

### Funcionalidades principales:

* Autenticación y manejo de sesión por rol.
* Panel de administración de usuarios.
* Panel de rescatista para gestión de animales y seguimiento.
* Panel de adoptante para visualización de animales y creación de solicitudes.
* Consumo de APIs REST mediante **cURL**.
* Interfaces responsivas con **Bootstrap** y feedback visual con alertas.

---

## 🔐 Roles del Sistema

* **Administrador**: gestión completa de usuarios (activar, desactivar, eliminar).
* **Rescatista**: publicación y gestión de animales, seguimiento de adopciones.
* **Adoptante**: visualización de animales, envío de solicitudes y recepción de notificaciones.

---

## 🛠️ Tecnologías Utilizadas

**Backend**

* Node.js
* Express
* MySQL
* Axios
* Morgan

**Frontend**

* PHP
* Bootstrap
* HTML5 / CSS3
* JavaScript

**Otros**

* Git & GitHub
* Arquitectura de microservicios

---

## 🚀 Objetivo del Proyecto

Este proyecto tiene como finalidad aplicar principios de **arquitectura distribuida**, separación de responsabilidades y consumo de servicios, simulando un entorno real de producción a nivel académico y profesional.

---

## 📎 Notas

* Proyecto ejecutado en entorno local.
* Cada microservicio corre de forma independiente.
* Pensado para escalar o migrar fácilmente el frontend a otro framework (React, Vue, etc.).
