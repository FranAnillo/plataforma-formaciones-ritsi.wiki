# Guía de Inicio Rápido

Sigue estos pasos para configurar y ejecutar la aplicación en tu máquina local.

## Prerrequisitos

Asegúrate de tener instalados los siguientes programas:
*   **Node.js** (v18 o superior)
*   **Python** (v3.9 o superior)
*   **MongoDB**

## 1. Configuración del Backend

El backend está construido con FastAPI y se conecta a una base de datos MongoDB.

1.  **Navega al directorio del backend:**
    ```bash
    cd backend/
    ```

2.  **Crea un entorno virtual (recomendado):**
    ```bash
    python3 -m venv venv
    source venv/bin/activate  # En Windows: venv\Scripts\activate
    ```

3.  **Instala las dependencias:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configura las variables de entorno:**
    Crea un archivo `.env` en el directorio `backend/` y añade las siguientes variables, ajustando los valores según tu configuración:
    ```env
    MONGO_URL="mongodb://localhost:27017"
    DB_NAME="plataforma_formativa_ritsi"
    SECRET_KEY="tu_clave_secreta_aqui"
    ```

5.  **Ejecuta el servidor:**
    ```bash
    uvicorn server:app --reload
    ```
    El backend estará disponible en `http://127.0.0.1:8000`.

## 2. Configuración del Frontend

El frontend está construido con React y Tailwind CSS.

1.  **Navega al directorio del frontend:**
    ```bash
    cd frontend/
    ```

2.  **Instala las dependencias:**
    ```bash
    npm install
    ```

3.  **Configura las variables de entorno:**
    Crea un archivo `.env` en el directorio `frontend/` y define la URL del backend:
    ```env
    REACT_APP_BACKEND_URL=http://127.0.0.1:8000
    ```

4.  **Ejecuta la aplicación:**
    ```bash
    npm start
    ```
    La aplicación estará disponible en `http://localhost:3000`.

## 3. Inicialización de Datos

Para que la plataforma funcione correctamente, necesitas cargar algunos datos iniciales.

1.  **Crear un usuario Administrador:**
    Ejecuta el siguiente script desde el directorio raíz del proyecto, reemplazando los valores de ejemplo:
    ```bash
    python3 scripts/create_admin.py "admin@ritsi.org" "Administrador Principal"
    ```

2.  **Inicializar las universidades (opcional):**
    El script `init_universities.py` puede usarse para poblar la base de datos con una lista de universidades.
    ```bash
    python3 scripts/init_universities.py
    ```
