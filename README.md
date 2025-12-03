# CBTis 116

Sanchez Perez Lucia/Sandoval Alfredo Grupo:5BM PG
Práctica Evaluatoria Parcial 3
Construye aplicaciones web
Profesor/a:
Jose Christian Romero Hernandez

---

# ÍNDICE

*   Introducción
*   Explicación de Comandos
*   Arquitectura MV
*   Descripción de Archivos del Proyecto Django
*   Actualizaciones del Proyecto (Parcial 3)
*   Resultado del Proyecto
*   Conclusión

---

# Introducción

**Django** es un framework avanzado que facilita construir aplicaciones web de forma rápida, ordenada y con un alto nivel de seguridad. Incluye distintas herramientas que simplifican el trabajo de los desarrolladores, como un panel de administración listo para usar que permite modificar información sin necesidad de entrar directamente al código. Además, cuenta con un sistema de autenticación incorporado, un ORM para manejar bases de datos y aprovecha la velocidad y eficiencia de Python.

También, gracias a la librería Pillow, se pueden crear scripts que mejoran la gestión y visualización de imágenes dentro del proyecto.

---

# Explicación de Comandos

`cd Documents:`
Indica que queremos movernos al directorio Documents. Sirve para ubicarnos en la carpeta donde crearemos el nuevo proyecto.

`md dj_projects:`
Este comando crea un nuevo directorio llamado dj_projects; es decir, genera una carpeta donde trabajaremos.

`cd dj_projects:`
Nos traslada a la carpeta dj_projects, donde empezaremos a guardar los archivos del proyecto.

`md dj_marketplace:`
Creamos otra carpeta dentro de la anterior, esta vez llamada dj_marketplace.

`cd dj_marketplace:`
Entramos en la carpeta recién creada.

`python -m venv venv:`
Genera un entorno virtual, lo que permite tener una instalación independiente de Python y sus paquetes.

`venv\Scripts\activate:`
Activa el entorno virtual para trabajar de manera aislada.

`pip install django:`
Instala Django dentro del entorno virtual.

`django-admin startproject marketplace_main:`
Crea la estructura base de un proyecto Django con el nombre marketplace_main

`cd marketplace_main:`
Entramos al directorio principal del proyecto que acabamos de crear.

`pip install pillow:`
Instala la librería Pillow para trabajar con imágenes.

`pip list:`
Muestra todos los paquetes instalados en el entorno virtual junto con sus versiones.

`pip freeze > requirements.txt:`
Guarda en un archivo llamado requirements.txt la lista de dependencias instaladas, útil para replicar el proyecto en otro entorno.

`python manage.py startapp store:`
Crea una nueva aplicación dentro del proyecto, en este caso llamada store.

`dir:`
Muestra el contenido de la carpeta actual para confirmar que “store” fue creada correctamente.

`python manage.py makemigrations:`
Genera archivos de migraciones basados en los modelos creados o modificados.

`python manage.py migrate:`
Aplica las migraciones a la base de datos y confirma que todo funciona adecuadamente.

`python manage.py createsuperuser:`
Crea un usuario administrador para acceder al panel de administración de Django.

`python manage.py runserver:`
Ejecuta el servidor local de desarrollo de Django.

`code .`
Abre Visual Studio Code en la carpeta actual para editar el proyecto.

---

# Arquitectura MV

Django utiliza el patrón de MVT (Model–View–Template) para organizar el funcionamiento interno de una aplicación. Su objetivo es estructurar el código de forma clara, ordenada y fácil de mantener.

*   **Model:** administra los datos y define cómo se almacenan en la base de datos.
*   **View:** contiene la lógica principal de la aplicación.
*   **Template:** controla cómo se presentan los datos al usuario.

**Funcionamiento:**
1. El usuario envía una solicitud HTTP.
2. Django revisa el archivo `urls.py` para saber qué vista debe manejar la petición.
3. La vista procesa la información; si requiere datos, consulta los modelos.
4. Los datos procesados pasan al template.
5. Django devuelve una respuesta al navegador del usuario.

---

# Descripción de Archivos del Proyecto Django

## settings.py

Este archivo contiene toda la configuración principal del proyecto. Ahí se definen parámetros como las aplicaciones instaladas, el idioma, la zona horaria, la base de datos y más. Es comparable al menú de ajustes de un teléfono: desde allí se modifican todos los aspectos esenciales para que el proyecto funcione correctamente.

## urls.py

Este archivo controla las rutas del sitio. Allí se especifica qué vista debe ejecutarse según la dirección que solicite el usuario. Es como el mapa del proyecto: indica hacia dónde debe dirigirse cada petición. Sin él, Django no sabría qué mostrar en cada página del sitio.

## models.py

Aquí se definen los modelos, que representan las tablas de la base de datos. Cada modelo es una clase de Python con campos que se convertirán en columnas. Gracias al ORM de Django, no es necesario escribir código SQL: Django se encarga de convertir los modelos en tablas y manejar los datos internamente. En resumen, `models.py` describe cómo se almacenará la información dentro de la aplicación.

## views.py

Este archivo contiene las funciones o clases que responden a las solicitudes del usuario. Las vistas:
*   Ejecutan la lógica del proyecto
*   Obtienen y manipulan datos de los modelos
*   Renderizan plantillas o devuelven respuestas directas
*   Controlan lo que el usuario verá en cada URL

Las vistas son el punto intermedio entre la base de datos y la interfaz visual.

## Templates / store

Esta carpeta guarda las plantillas HTML de la aplicación store. Aquí se encuentran los archivos que definen la apariencia del sitio, como `base.html`, `home.html`, etc.

---

# Actualizaciones del Proyecto (Parcial 3)

## Forms.py

En este archivo se agregaron tres formularios nuevos: `LoginForm`, `SignupForm`, `NewItemForm`.

*   **LoginForm**: Permite que un usuario ingrese sus credenciales y acceda a su cuenta.
*   **SignupForm**: Formulario para registrar nuevos usuarios. Guarda nuevos usuarios y los integra al sistema.
*   **NewItemForm**: Este formulario permite agregar nuevos productos. Muestra un formulario que permite crear un nuevo artículo desde la app.

## Views.py

Actualizaciones de vistas agregadas durante la clase:

*   **`login()`**: Procesa el inicio de sesión. El usuario ingresa credenciales y es redirigido al inicio.
*   **`logout_user()`**: Cierra la sesión. El sistema borra la sesión y regresa al login.
*   **`detail()`**: Muestra la vista detallada de un producto. Carga la página del objeto usando su ID.
*   **`add_item()`**: Añade un nuevo artículo usando el formulario. Permite registrar productos desde el panel de usuario.

## Decorador `@login_required`

Este decorador se utiliza para impedir que usuarios no autenticados accedan a ciertas páginas. Si un usuario no está logueado, Django lo redirige al login automáticamente.

## Archivos actualizados (Templates)

Se actualizaron los siguientes archivos:

*   `item.html` — muestra un producto
*   `login.html` — formulario de acceso
*   `signup.html` — registro de usuario
*   `navigation.html` — barra de navegación
*   `form.html` — plantilla genérica para formularios

## Ejecución del Proyecto

Se corre con:
`python manage.py runserver`

Y se prueba cada ruta:
*   `/login`
*   `/signup`
*   `/item/ID`
*   `/add`

---

# Resultado del Proyecto

Se integraron los formularios, vistas, plantillas y rutas necesarias para crear un marketplace funcional con manejo de usuarios.

---

# Conclusión

Este proyecto permitió reforzar el uso de Django a través de la práctica: creación de modelos, manejo de rutas, trabajo con formularios, sesiones, imágenes y autenticación. También fortalecimos la colaboración en equipo y la comprensión del flujo completo de una aplicación web. Con estas actualizaciones, el proyecto `marketplace_main` se acerca mucho más a su objetivo.

