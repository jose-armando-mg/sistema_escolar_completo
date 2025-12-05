# Sistema Escolar Completo

Plataforma web para la gestión y administración de escuelas. Incluye un backend con Django y un frontend web en Angular.

## Descripción

Este proyecto es un sistema completo de gestión escolar que permite administrar estudiantes, maestros y eventos académicos. 
Proporciona un panel de control para visualizar la información, registrar usuarios y gráficas de información de usuarios.

## Tecnologías Utilizadas

Backend: Django, Django REST Framework, MySQL
Frontend: Angular, TypeScript, SCSS

## Estructura del Proyecto

La aplicación está dividida en dos carpetas principales:

- **sistema_escolar_api**: Backend desarrollado en Django con endpoints REST
- **sistema_escolar_webapp**: Frontend desarrollado en Angular

## Instalación

### Requisitos
- Python (Django)
- Typescript
- Angular
- HTML
- SCSS
- MySQL 
- Git

### Backend

1. Acceder a la carpeta del backend:
```bash
cd sistema_escolar_api
```

2. Crear entorno virtual:
```bash
python -m venv venv
source venv/bin/activate
```

3. Instalar dependencias:
```bash
pip install -r requirements.txt
```

4. Configurar la base de datos en `dev_sistema_escolar_api/settings.py`

5. Ejecutar migraciones:
```bash
python manage.py migrate
```

6. Iniciar el servidor:
```bash
python manage.py runserver
```

El API estará disponible en http://localhost:8000

### Frontend

1. Acceder a la carpeta del frontend:
```bash
cd sistema_escolar_webapp
```

2. Instalar dependencias:
```bash
npm install
```

3. Iniciar el servidor de desarrollo:
```bash
ng serve
```

La aplicación estará disponible en [http://localhost:4200](https://sistema-escolar-webapp-armando-mont.vercel.app/)

## Funcionalidades

- Gestión de estudiantes: crear, editar, eliminar 
- Gestión de maestros: registro y asignación de materias
- Gestión de administradores: control total del sistema
- Eventos académicos: creación y gestión de eventos del colegio
- Gráficas y reportes: visualización de datos del sistema
- Autenticación de usuarios con login seguro

## Endpoints Principales de la API

- POST /api/auth/login - Iniciar sesión
- GET /api/users/ - Listar usuarios
- POST /api/users/ - Crear usuario
- GET /api/alumnos/ - Listar estudiantes
- POST /api/alumnos/ - Crear estudiante
- GET /api/maestros/ - Listar maestros
- POST /api/maestros/ - Crear maestro
- GET /api/eventos/ - Listar eventos académicos
- POST /api/eventos/ - Crear evento
