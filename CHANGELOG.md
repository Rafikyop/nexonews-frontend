# Historial de cambios de NexoNews

Este documento registra los cambios más importantes realizados en NexoNews durante su desarrollo y las tres entregas de la asignatura Énfasis Profesional I (Integración Continua) del Politécnico Grancolombiano.

El historial incluye el desarrollo inicial de la aplicación Angular, la implementación de Docker y GitHub Actions, la integración con Jenkins y la incorporación de CircleCI como segundo servicio de integración continua en la nube.

Las versiones utilizan el formato de versionado semántico `MAJOR.MINOR.PATCH`. Mientras el proyecto se encuentra en desarrollo académico, se emplean versiones `0.x.x`.

## [0.4.0] - 2026-12-06

### Agregado

- Configuración de CircleCI como segundo servicio de integración continua en la nube, complementando GitHub Actions y Jenkins.
- Creación del archivo `.circleci/config.yml` con las etapas de obtención de código, construcción de imágenes, inicio de servicios y pruebas de integración.
- Reutilización de `jenkins/test-integration.js` para ejecutar las mismas comprobaciones HTTP en Jenkins y CircleCI.
- Configuración de la contraseña de PostgreSQL como variable de entorno protegida dentro de CircleCI.
- Documentación del historial del proyecto mediante `CHANGELOG.md`.

### Verificado

- Construcción de las imágenes Docker del frontend Angular/Nginx y del backend Node.js/Express.
- Inicio de los servicios `web`, `api` y `db` mediante Docker Compose.
- Creación de la tabla `noticias` en PostgreSQL.
- Ejecución satisfactoria de las pruebas de creación y recuperación de noticias.
- Finalización exitosa del job `build-and-test` en CircleCI.

### Problemas solucionados

- La primera ejecución de CircleCI falló debido a que no se encontraba configurada la variable de entorno `POSTGRES_PASSWORD`.
- Se registró la variable en la configuración del proyecto y se ejecutó nuevamente el workflow, obteniendo un resultado satisfactorio.

### Commits relevantes

- `4de838df`: integración inicial del pipeline de CircleCI.
- Commit posterior de documentación: incorporación del historial de versiones.

## [0.3.0] - 2026-11-24

### Agregado

- Instalación y configuración de Jenkins mediante Docker Compose.
- Creación del archivo `jenkins/Dockerfile` para incorporar las herramientas Docker CLI y Docker Compose a Jenkins.
- Configuración de Docker-in-Docker para construir imágenes y ejecutar contenedores de prueba.
- Instalación y verificación de los plugins Git, GitHub, Pipeline y Docker Pipeline.
- Configuración del trabajo `NexoNews-CI` para descargar el `Jenkinsfile` desde la rama `main` de GitHub.
- Activación de Poll SCM mediante la expresión `H/2 * * * *` para detectar automáticamente nuevos commits.
- Administración de la contraseña de PostgreSQL a través de Jenkins Credentials.
- Implementación de un `Jenkinsfile` con las etapas Checkout, Build, Test y acciones posteriores.
- Creación de `jenkins/test-integration.js` para verificar la comunicación entre Nginx, Express y PostgreSQL.

### Corregido

- Error en la resolución del nombre del servicio Docker dentro de la infraestructura Jenkins.
- Problemas de interpretación de rutas Linux al utilizar comandos Docker desde Git Bash en Windows.
- Error de sintaxis provocado por un delimitador SQL en el pipeline.
- Error de interpretación del delimitador JavaScript durante la ejecución de las pruebas de integración.

### Verificado

- Jenkins detectó automáticamente nuevos commits mediante Poll SCM.
- El build número 4 terminó exitosamente con las etapas Checkout, Build, Test y Post Actions en verde.
- Las pruebas comprobaron la respuesta HTTP del endpoint de salud, la creación de una noticia mediante POST y su recuperación mediante GET.
- Los contenedores y volúmenes temporales se eliminaron después de la ejecución.

### Documentación

- Actualización del README para explicar la arquitectura del proyecto y el funcionamiento de Jenkins.

### Commits relevantes

- `110bb4c8`: incorporación del Jenkinsfile inicial.
- `ae2f0e15`: automatización de las construcciones y pruebas Docker.
- `b40283cc`: corrección de la ejecución SQL.
- `2d626470`: ejecución de las pruebas JavaScript desde un archivo independiente.
- `464eec19`: actualización del README con la configuración de Jenkins.

## [0.2.0] - 2026-11-23

### Desarrollo en la rama feature/docker-ci

La infraestructura de contenedores y la primera automatización de pruebas se desarrollaron inicialmente en la rama `feature/docker-ci`, para mantener estos cambios separados de la rama principal durante su implementación.

### Agregado

- Configuración de un Dockerfile multietapa para compilar Angular con Node.js y servir la aplicación mediante Nginx.
- Configuración del Dockerfile del backend Node.js y Express.
- Incorporación del archivo `compose.yaml` con los servicios `web`, `api` y `db`.
- Integración de PostgreSQL con un volumen persistente para almacenar noticias.
- Configuración de la red Docker `nexonews-network`.
- Comunicación entre Nginx y Express mediante el nombre de servicio `api`.
- Comunicación entre Express y PostgreSQL mediante el nombre de servicio `db`.
- Implementación de los endpoints `/api/health`, `GET /api/noticias` y `POST /api/noticias`.
- Creación del workflow `.github/workflows/docker-ci.yml` para ejecutar pruebas automatizadas mediante GitHub Actions.
- Incorporación de `.env.example` y archivos `.dockerignore`.

### Mejorado

- Definición de versiones específicas para las imágenes base de Docker.
- Configuración de dependencias de inicio y comprobación de disponibilidad de PostgreSQL.
- Manejo de variables de entorno para evitar almacenar contraseñas reales en GitHub.

### Verificado

- Construcción de las imágenes Docker del frontend y el backend.
- Inicio de los tres servicios mediante Docker Compose.
- Comunicación HTTP entre Nginx y Express.
- Escritura y lectura de noticias mediante la API y PostgreSQL.
- Persistencia de registros comprobada mediante DBeaver.
- Ejecución satisfactoria del workflow de GitHub Actions.

### Integración en main

Los cambios realizados en `feature/docker-ci` fueron integrados posteriormente en `main` mediante el Pull Request #1.

Esta integración permitió consolidar la aplicación Angular y la infraestructura Docker dentro de la rama principal del repositorio.

### Commits relevantes

- `cb2af4b3`: configuración inicial de los contenedores Docker.
- `9e1c7d7d`: documentación de la primera entrega y preparación de la API.
- `c30c80ed`: integración de PostgreSQL y pruebas automatizadas.
- `3ee6c89d`: definición de versiones específicas de imágenes Docker.
- `d0dde6f3`: integración de `feature/docker-ci` mediante Pull Request #1.

## [0.1.0] - 2026-10-12

### Agregado

- Estructura inicial del proyecto NexoNews.
- Migración de la aplicación web a Angular.
- Configuración de rutas y componentes reutilizables.
- Implementación de páginas de inicio, listado y detalle de noticias.
- Funcionalidad de búsqueda y filtrado de noticias.
- Gestión de favoritos mediante `localStorage`.
- Formularios de contacto y administración de noticias.
- Implementación de autenticación simulada y protección de rutas administrativas mediante un guard.

### Mejorado

- Actualización de las páginas de Angular mediante componentes y servicios.
- Organización de los estilos globales.
- Consolidación del frontend Angular y eliminación de archivos anteriores que ya no eran necesarios.
- Actualización de la documentación del proyecto.
- Incorporación de la dirección de despliegue en Vercel.

### Commits relevantes

- `0d56a3e4`: estructura inicial y renderizado de noticias.
- `b74a73d6`: configuración de la estructura y las rutas Angular.
- `72ccbec5`: implementación de autenticación y gestión de noticias en Angular.
- `012faa4b`: protección de rutas administrativas.
- `9144b4cf`: consolidación del proyecto Angular.
- `f8a7105a`: incorporación de la dirección del despliegue.

---

## Repositorio

https://github.com/Rafikyop/nexonews-frontend

## Convención de versionado

Se utiliza el formato `vMAJOR.MINOR.PATCH` para identificar las versiones del proyecto.

- **MAJOR:** cambios incompatibles con versiones anteriores.
- **MINOR:** incorporación de nuevas funcionalidades compatibles.
- **PATCH:** correcciones que no modifican la funcionalidad principal.

Las versiones `0.x.x` indican que NexoNews continúa en una etapa de desarrollo.

Cada versión se identifica mediante una etiqueta de Git asociada con un commit específico del historial del proyecto.
