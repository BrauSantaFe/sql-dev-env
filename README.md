# Entorno de Desarrollo Local para SQL (MySQL)

Este repositorio contiene la configuración estandarizada para levantar un servidor local de MySQL de forma rápida, aislada y eficiente utilizando **Docker Compose**. Ideal como infraestructura base para proyectos de análisis de datos, prácticas de SQL y pruebas de rendimiento.

## Características del Entorno

- **Persistencia de Datos:** Configurado mediante un volumen administrado por Docker (`mysql_data`), asegurando que las bases de datos y tablas no se borren al apagar el contenedor.
- **Soporte de Idioma Completo:** Configurado con el juego de caracteres `utf8mb4` y colación `utf8mb4_unicode_ci`, garantizando el soporte nativo de acentos, eñes, diéresis y emojis sin corromper el texto.
- **Optimización de RAM:** El contenedor utiliza una política de reinicio `restart: "no"`, evitando el consumo innecesario de memoria en segundo plano cuando no se está trabajando.



### Requisitos Previos
- Tener instalado **Docker** y **Docker Compose**.
- Un cliente de bases de datos (como **TablePlus** o **MySQL Workbench**).

### Pasos para iniciar

1. Clona este repositorio o copia los archivos en tu carpeta de trabajo.
2. Levanta el servidor ejecutando en tu terminal:
   ```bash
   docker compose up -d

Host: 127.0.0.1 o localhost

Puerto: 3306

Usuario: root

Contraseña: password

## para terminar
docker compose down

# sql-dev-env
