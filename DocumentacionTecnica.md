# Arquitectura de fichero

## Centralización de los endpoints
Todos los endpoints de la aplicación se encuentran centralizados en un único módulo para facilitar el mantenimiento y la escalabilidad del proyecto.

## Niveles de persistencia
Se define el uso de mecanismos de persistencia según la funcionalidad:

### Login
  - Uso de localStorage para almacenar el token de sesión
  - Uso de Context API para la gestión del estado global del usuario autenticado

## Fetching de datos

La obtención de datos se divide en dos tipos de vistas:

- Vistas dinámicas
  - Datos obtenidos mediante peticiones a la API
  - Contenido que cambia según la interacción del usuario

- Vistas estáticas
  - Contenido fijo o precargado
  - No requiere llamadas constantes al backend

## Autenticación
El sistema de autenticación se basa en:

- JWT (JSON Web Token) para la gestión de sesiones seguras y la validación de usuarios

## CSS
El maquetado y personalizacion de la web se basa en:

- [Tailwind](https://tailwindcss.com/)

## Gestión de imágenes (opcional)
La aplicación puede incluir un sistema de gestión de imágenes que contemple la subida, almacenamiento y renderizado de archivos.