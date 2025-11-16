# Cómo Contribuir

¡Gracias por tu interés en contribuir a la Plataforma Formativa de RITSI! Toda ayuda es bienvenida, ya sea reportando errores, sugiriendo nuevas funcionalidades o escribiendo código.

## ¿Cómo puedo ayudar?

*   **Reportando Errores:** Si encuentras un bug, por favor, crea un [Issue](https://github.com/FranAnillo/plataforma-formaciones-ritsi/issues) detallando el problema, los pasos para reproducirlo y la versión que estás utilizando.
*   **Sugiriendo Mejoras:** ¿Tienes una idea para una nueva funcionalidad? ¡Nos encantaría escucharla! Abre un [Issue](https://github.com/FranAnillo/plataforma-formaciones-ritsi/issues) y descríbela.
*   **Escribiendo Código:** Si quieres solucionar un bug o implementar una nueva característica, sigue los pasos que se detallan a continuación.

## Proceso de Contribución de Código

1.  **Haz un Fork del Repositorio**
    Haz clic en el botón "Fork" en la esquina superior derecha de la página del repositorio para crear una copia en tu propia cuenta de GitHub.

2.  **Clona tu Fork**
    Clona el repositorio a tu máquina local:
    ```bash
    git clone https://github.com/FranAnillo/plataforma-formaciones-ritsi.git
    cd plataforma-ritsi
    ```

3.  **Crea una Nueva Rama**
    Crea una rama descriptiva para tus cambios. Usa un prefijo como `feature/` para nuevas funcionalidades o `fix/` para correcciones de errores.
    ```bash
    # Para una nueva funcionalidad
    git checkout -b feature/nombre-de-la-funcionalidad

    # Para una corrección de error
    git checkout -b fix/descripcion-del-error
    ```

4.  **Realiza tus Cambios**
    Escribe tu código siguiendo las guías de estilo y las convenciones del proyecto. Asegúrate de que tu código sea claro y esté bien comentado si es necesario.

5.  **Confirma tus Cambios (Commit)**
    Añade tus cambios y crea un commit con un mensaje claro y descriptivo.
    ```bash
    git add .
    git commit -m "feat: Añade la funcionalidad X" 
    # o "fix: Corrige el error Y en el componente Z"
    ```

6.  **Sube tus Cambios (Push)**
    Sube tu rama a tu repositorio fork en GitHub.
    ```bash
    git push origin feature/nombre-de-la-funcionalidad
    ```

7.  **Crea un Pull Request (PR)**
    Ve a tu fork en GitHub y verás un botón para crear un "Pull Request". Rellena la plantilla del PR, explicando qué cambios has hecho y por qué. Si tu PR soluciona un Issue existente, asegúrate de mencionarlo (ej. "Closes #123").

## Guía de Estilo

*   **General:** Intenta seguir el estilo de código existente.
*   **Frontend (JavaScript/React):** El proyecto utiliza Prettier para el formateo automático. Asegúrate de ejecutarlo antes de hacer commit.
*   **Backend (Python):** Sigue las convenciones de PEP 8.

Una vez que envíes tu Pull Request, será revisado por los mantenedores del proyecto. ¡Gracias de nuevo por tu contribución!
