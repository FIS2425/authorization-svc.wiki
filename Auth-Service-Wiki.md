¡Bienvenido a la wiki del microservicio **Auth Service**! Este microservicio forma parte del proyecto **CloudMedix**, un sistema cloud diseñado para la gestión de consultoría médica.

A continuación se detalla toda la información requerida en relación al **Equipo 1**, formado por **Antonio Rodríguez** y **Álvaro González**

# Nivel de acabado

# Descripción de la aplicación

**CloudMedix** es una aplicación de consultoría médica diseñada para gestionar de manera eficiente los procesos relacionados con una clínica o sistema de salud mediante una arquitectura basada en microservicios. Cada microservicio tiene una funcionalidad específica, como la autenticación de usuarios, gestión de pagos, notificaciones, historial clínico, turnos laborales, y citas médicas.

La aplicación permite a los usuarios realizar operaciones críticas como programar citas, gestionar datos de pacientes y personal, y procesar pagos, garantizando modularidad, escalabilidad y facilidad de mantenimiento. Además, incluye un sistema de registro de eventos para el monitoreo y auditoría de las operaciones realizadas.

# Descomposición en microservicios

Nuestro equipo ha sido el responsable de implementar los microservicios de **_authorization_** y **_logger_**.

| Nombre del Microservicio     | Puerto | Descripción                                                     | Pareja asociada                         |
|------------------------------|--------|-----------------------------------------------------------------|-----------------------------------------|
| Auth Service                | 3001   | Servicio de autenticación y gestión de sesiones.               | **Antonio Rodríguez y Álvaro González** [Enlace al microservicio](https://github.com/FIS2425/authorization-svc)  |
| Payment Service             | 3003   | Servicio de procesamiento de pagos.                            | María García y Manuel Sánchez           |
| Alert Service               | 3004   | Servicio de notificación y alertas.                            | Carlos Baquero y Aitor Rodríguez        |
| Clinical History Service    | 3005   | Servicio de gestión del historial clínico de pacientes.        | Daniel Arriaza y Rafael González        |
| Patient Service             | 3006   | Servicio de gestión de datos de pacientes.                     | María García y Manuel Sánchez           |
| Staff Service               | 3007   | Servicio de gestión de datos de personal.                      | Carlos Baquero y Aitor Rodríguez        |
| Clinic Service              | 3003   | Servicio de gestión de información de clínicas.                | María García y Manuel Sánchez           |
| Event Logger                | 3009   | Servicio de registro de eventos del sistema.                   | **Antonio Rodríguez y Álvaro González** [Enlace al microservicio](https://github.com/FIS2425/logger-svc)    |
| Work Shift Service          | 3011   | Servicio de gestión de turnos laborales del personal.          | Álvaro Bernal y Adrián Romero           |
| Appointment Service         | 3012   | Servicio de programación de citas médicas.                     | Álvaro Bernal y Adrián Romero           |

![image](https://github.com/user-attachments/assets/868fcdd7-5a30-4475-9fde-0e275f1987e9)

# Customer Agreement

El Customer Agreement de la aplicación CloudMedix se encuentra disponible en nuestro repositorio de documentación: [Enlace al Customer Agreement](https://github.com/FIS2425/docs/tree/main/agreement)

# Descripción del API Rest

## Authorization

## Logger

# Justificación de los requisitos

# Análisis de los esfuerzos