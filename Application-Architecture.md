# Arquitectura de la Aplicación

La plataforma sigue una arquitectura cliente-servidor desacoplada.

## Frontend

Construido con **React 19**, el frontend es una Single-Page Application (SPA) responsable de toda la interfaz de usuario.

*   **Librerías Clave:**
    *   `react-router-dom`: Para la gestión de rutas y navegación.
    *   `axios`: Para realizar peticiones HTTP al backend.
    *   `tailwindcss`: Framework CSS para un diseño rápido y responsivo.
    *   `shadcn/ui`: Colección de componentes de UI reutilizables.
    *   `lucide-react`: Biblioteca de iconos.
    *   `sonner`: Para mostrar notificaciones (toasts).

*   **Estructura de Carpetas (`src/`):**
    *   `components/`: Componentes de UI reutilizables (botones, diálogos, etc.).
    *   `context/`: Proveedores de contexto de React (ej. `ThemeProvider`).
    *   `pages/`: Componentes que representan páginas completas (dashboards, landing, etc.).
    *   `static/`: Archivos estáticos como imágenes y logos.

*   **Modo Claro/Oscuro:**
    La aplicación utiliza un `ThemeProvider` que aprovecha el Contexto de React y `localStorage` para gestionar y persistir el tema. Los estilos se aplican condicionalmente usando la variante `dark:` de Tailwind CSS.

## Backend

Construido con **FastAPI**, el backend expone una API REST para gestionar todos los datos de la aplicación.

*   **Librerías Clave:**
    *   `fastapi`: El framework principal para construir la API.
    *   `pydantic`: Para la validación y serialización de datos.
    *   `motor`: Driver asíncrono para interactuar con MongoDB.
    *   `python-jose`: Para la gestión de tokens JWT (si se implementara autenticación propia).

*   **Estructura del Código:**
    El archivo `server.py` contiene la lógica principal, incluyendo:
    *   Definición de los modelos de datos con Pydantic.
    *   Configuración de la conexión a la base de datos.
    *   Definición de los endpoints de la API (rutas).

## Base de Datos

Se utiliza **MongoDB** como base de datos NoSQL, lo que ofrece flexibilidad para almacenar documentos con estructuras complejas.

*   **Colecciones Principales:**
    *   `users`: Almacena la información de todos los usuarios y sus roles.
    *   `content`: Guarda los contenidos formativos, incluyendo sus archivos y cuestionarios.
    *   `assignments`: Registra las asignaciones de contenido a usuarios o roles.
    *   `progress`: Realiza el seguimiento del progreso de cada usuario en cada contenido.
    *   `universities`: Lista de universidades disponibles en la plataforma.
