# Framework MVC en PHP

Este proyecto es un framework personalizado implementado en PHP, siguiendo la arquitectura Modelo-Vista-Controlador (MVC). Está diseñado como base para construir aplicaciones con módulos principales gestionados de manera independiente.

## 📦 Módulos Incluidos

Actualmente, el framework cuenta con los siguientes módulos base preconfigurados para la gestión de entidades fundamentales:
- **Persona**
- **Sexo**
- **Dirección**
- **Teléfono**
- **Estado Civil**

## 📂 Estructura del Proyecto

El proyecto está organizado en los siguientes directorios dentro de la carpeta principal (`eysphp5amicrosft`):

- `app/` - Contiene la lógica principal de la aplicación. Aquí se encuentran los Controladores (`controllers`), Modelos (`models`) y Vistas (`views`) para cada uno de los módulos.
- `config/` - Archivos de configuración general (por ejemplo, conexión a la base de datos).
- `public/` - Directorio que debe ser expuesto por el servidor web y por donde ingresa el cliente. Incluye estilos, scripts, de ser el caso, y el punto de entrada principal (ej. `index.php`).
- `routes/` - Archivos de enrutamiento (como `web.php`) que redirigen las peticiones hacia los controladores correspondientes.

## 🚀 Requisitos y Configuración

- **Servidor Web**: Apache (recomendado con XAMPP o WAMP).
- **PHP**: Versión compatible con sintaxis moderna (ej. PHP 8+).
- **Base de Datos**: MySQL / MariaDB (si el sistema cuenta con su propia configuración).

## 🛠️ Cómo Ejecutar el Proyecto

1. Clona o descarga este repositorio dentro de tu carpeta `htdocs` en XAMPP (por defecto, `C:\xampp\htdocs\`).
2. Levanta los servicios de **Apache** y **MySQL** desde el Panel de Control de XAMPP.
3. Asegúrate de configurar la base de datos (revisando en la carpeta `config`) si es requerida por los módulos.
4. Para visualizar la aplicación, en tu navegador accede a:
   `http://localhost/framework/eysphp5amicrosft/public/` *(Ajusta esta ruta dependiendo del `index.php` principal del proyecto).*

## 🧩 Flujo de Trabajo (Routing)

La carpeta `routes` contiene la configuración de las rutas, gestionando en su mayoría un flujo controlado (Switch/Controller) para llamar vistas o ejecutar acciones usando clases en función del requerimiento de los módulos.
