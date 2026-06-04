# API REST Biblioteca Central 📚

Este proyecto es una API REST profesional construida con **Django** y **Django REST Framework (DRF)** para dar solución integral al control de un sistema de bibliotecas. Permite gestionar el catálogo de libros, clasificar autores y controlar de forma automatizada el ciclo de vida de los préstamos e inventarios.

---

## 🛠️ Arquitectura y Tecnologías
* **Backend:** Django 5.0+ & Django REST Framework (DRF).
* **Autenticación:** JSON Web Tokens (JWT) mediante `djangorestframework-simplejwt`.
* **Base de Datos:** PostgreSQL (Producción/SENA) / SQLite (Desarrollo local).
* **Control de Versiones:** Git mediante la metodología **Git Flow** (ramas: `main`, `develop`, `feature/*`).

---

## 📊 Modelo de Datos (Esquema)
El sistema cuenta con tres entidades principales estrechamente validadas:
1.  **Autor:** Almacena nombre, apellidos, nacionalidad y biografía.
2.  **Libro:** Contiene título, fecha de publicación, editorial, un código **ISBN único** y `ejemplares_disponibles` (stock). Está enlazado a un *Autor* mediante una relación de clave foránea (`ForeignKey`).
3.  **Préstamo:** Vincula a un usuario con un *Libro*. Registra fecha de salida, fecha límite de entrega y estado del préstamo (Activo, Devuelto, Moroso).

---

### 1. Clonar el repositorio y acceder a la carpeta
```bash
git clone [https://github.com/maicolnore10-ops/DJANGO_BIBLIOTECA/]
