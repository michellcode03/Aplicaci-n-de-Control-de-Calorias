# Backend - Aplicación de Control de Calorías

## Descripción

Backend desarrollado con **Node.js**, **Express** y **MongoDB** para una aplicación móvil en **Swift** orientada al seguimiento de la alimentación y el control de calorías.

La API permite gestionar usuarios, autenticación, perfiles, comidas, recetas, favoritos y estadísticas nutricionales. Además, integra la API de **Spoonacular** para obtener información nutricional y recetas.

Este proyecto representa uno de los desarrollos Backend más completos de mi portafolio, ya que integra autenticación, base de datos, consumo de APIs externas y múltiples módulos funcionales.

## Funcionalidades

### Autenticación

* Registro de usuarios.
* Inicio de sesión mediante JWT.
* Recuperación de contraseña.
* Cambio de contraseña.

### Perfil

* Información del usuario.
* Objetivos nutricionales.
* Género.
* Nivel de actividad.

### Alimentación

* Registro de comidas.
* Consulta de alimentos.
* Cálculo de calorías.
* Lista de comidas.
* Consulta de recetas.
* Consulta de recetas por ID.

### Favoritos

* Agregar favoritos.
* Mostrar favoritos.
* Eliminar favoritos.

### Estadísticas

* Estadísticas nutricionales.
* Seguimiento del consumo de alimentos.

## Tecnologías utilizadas

* Node.js
* Express.js
* MongoDB
* Mongoose
* JavaScript
* JWT
* bcryptjs
* Spoonacular API

## Arquitectura

```text
controllers/
models/
routers/
services/
```

El proyecto está organizado siguiendo una separación por responsabilidades para facilitar el mantenimiento y la escalabilidad.

## Aplicación cliente

Esta API fue desarrollada para ser consumida por una aplicación móvil creada en **Swift**, encargándose de toda la lógica relacionada con autenticación, gestión de usuarios y procesamiento de la información nutricional.

## Docker

El proyecto incluye un archivo `docker-compose.yml` para facilitar el despliegue del entorno de desarrollo.

La base de datos **MongoDB** se ejecuta en un contenedor Docker con las siguientes características:

* MongoDB 6.0.
* Configuración mediante variables de entorno.
* Persistencia de datos utilizando volúmenes.
* Puerto personalizado para evitar conflictos con otras instancias locales.
* Inicio rápido del entorno de desarrollo mediante Docker Compose.

## Variables de entorno

El proyecto utiliza un archivo `.env` para gestionar información sensible, entre ellas:

* `JWT_SECRET`
* `MONGO_USER`
* `MONGO_PASS`
* `SPOONACULAR_KEY`


## Capturas
![Aplicacion](assets/imagen7.jpeg)
![Aplicacion](assets/imagen8.jpeg)
![Aplicacion](assets/imagen9.jpeg)
![Aplicacion](assets/imagen10.jpeg)
![Aplicacion](assets/imagen11.jpeg)

## Lo que aprendí

Durante este proyecto fortalecí conocimientos sobre:

* Diseño de APIs REST.
* Arquitectura Backend.
* Autenticación mediante JWT.
* Integración de APIs externas.
* Modelado de datos con MongoDB.
* Organización del código en múltiples módulos.
* Desarrollo de servicios para aplicaciones móviles.

## Mejoras futuras

* Migrar el proyecto a TypeScript.
* Documentar la API con Swagger.
* Incorporar pruebas automatizadas.
* Implementar Refresh Tokens.
* Optimizar consultas y rendimiento.

## Autor

**Michell Code**
