# Arquitectura del Proyecto

## Visión General

El proyecto 2025-Backend implementa una arquitectura de microservicios containerizada, donde cada componente del sistema se ejecuta en su propio contenedor Docker, facilitando el desarrollo, despliegue y escalabilidad.

## Componentes Principales

### Backend API (Node.js/Express)
- Maneja la lógica de negocio
- Expone endpoints RESTful
- Se comunica con la base de datos
- Implementa autenticación y autorización

### Frontend (React)
- Interfaz de usuario responsive
- Consume la API del backend
- Gestiona el estado de la aplicación
- Implementa rutas y navegación

### Base de Datos (MySQL)
- Almacena datos persistentes
- Se conecta con el backend a través de Sequelize ORM
- Mantiene la integridad de los datos

### Servidor Web (Nginx)
- Sirve la aplicación frontend
- Actúa como proxy inverso para el backend
- Maneja SSL/TLS
- Optimiza la entrega de contenido estático

## Comunicación entre Servicios

Los servicios se comunican principalmente a través de peticiones HTTP/HTTPS, siguiendo principios RESTful.

## Seguridad

- JWT para autenticación
- HTTPS para comunicación segura
- Validación de datos de entrada
- Políticas de CORS configuradas
