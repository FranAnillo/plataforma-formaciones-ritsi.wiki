# Características Detalladas

## 1. Sistema de Roles

La plataforma define varios roles con distintos niveles de permisos:

*   **Representante:**
    *   Visualiza y completa el contenido formativo que le ha sido asignado.
    *   Realiza cuestionarios y sigue su propio progreso.

*   **Universidad:**
    *   Visualiza a todos los representantes de su universidad.
    *   Asigna contenidos formativos disponibles a sus representantes.

*   **Junta Directiva:**
    *   Tiene la capacidad de asignar un contenido formativo a **todos** los representantes de todas las universidades con una sola acción.

*   **Escuela de Formación:**
    *   Crea y gestiona los contenidos formativos (archivos y cuestionarios).
    *   Asigna contenidos a usuarios individuales o a todos los representantes.

*   **Administrador:**
    *   Hereda los permisos de la Escuela de Formación.
    *   Tiene acceso a estadísticas generales de la plataforma.
    *   (Futuro) Gestión de usuarios y universidades.

## 2. Gestión de Contenidos

La creación de contenido es modular y flexible.

*   **Archivos:** Se pueden añadir múltiples archivos a un contenido. Cada archivo requiere:
    *   **Título:** Nombre descriptivo.
    *   **Tipo:** Video, PDF o Imagen.
    *   **URL de Google Drive:** Un enlace público o compartido para incrustar el contenido.
    *   **Descripción (opcional):** Texto adicional sobre el archivo.

*   **Cuestionarios:** Se pueden añadir múltiples cuestionarios. Cada uno incluye:
    *   **Título:** Nombre del cuestionario.
    *   **Porcentaje para aprobar:** Por defecto, 70%.
    *   **Preguntas:** Cada cuestionario puede tener múltiples preguntas.

## 3. Sistema de Cuestionarios

Las evaluaciones son una parte clave de la formación.

*   **Tipos de Preguntas:**
    1.  **Verdadero/Falso:** Una única respuesta correcta.
    2.  **Opción Múltiple (una respuesta):** Varias opciones, pero solo una es correcta.
    3.  **Opción Múltiple (varias respuestas):** El usuario puede seleccionar varias opciones correctas.

*   **Lógica de Aprobación:**
    *   El usuario debe responder a todas las preguntas para poder enviar el cuestionario.
    *   Se requiere un mínimo del 70% de aciertos para aprobar.
    *   Los intentos son ilimitados hasta que se aprueba.

## 4. Seguimiento de Progreso

La plataforma ofrece un seguimiento detallado:

*   **Acceso Condicional:** Los cuestionarios de un contenido solo se desbloquean después de que el usuario haya marcado todos los archivos de ese contenido como "completados".
*   **Visualización:** Tanto el usuario como los gestores (Universidad, Junta, etc.) pueden ver el porcentaje de progreso.
*   **Persistencia:** El estado de cada archivo y cuestionario se guarda en la base de datos.
