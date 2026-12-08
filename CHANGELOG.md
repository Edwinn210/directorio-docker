# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.

El formato se basa en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y el proyecto sigue el [Versionado Semántico](https://semver.org/lang/es/).

## [3.0.0] - 2026-12-07

### Added
- Segundo servicio de CI en la nube (CircleCI) con construccion y pruebas sobre los dos contenedores.
- Publicacion de imagenes en GitHub Container Registry (GHCR) desde GitHub Actions y CircleCI.
- Archivo `CHANGELOG.md` con versionado semantico.
- Documento final consolidado (Escenario 7 y 8).
- Diagrama del flujo completo de integracion continua.

### Changed
- El pipeline de Jenkins ahora construye las imagenes de los DOS servicios de la Entrega 1.
- El servicio MySQL se construye a partir de un Dockerfile propio (`database/Dockerfile`).
- Las imagenes se etiquetan por numero de build (`IMAGE_TAG`).
- Las referencias del documento se presentan en formato APA 7.

### Fixed
- El esquema de la base de datos se incluye dentro de la imagen MySQL, evitando el problema del bind-mount cuando Jenkins corre en un contenedor.

## [2.0.0] - 2026-11-22

### Added
- `Jenkinsfile` con etapas Checkout, Build, Test y bloque `post`.
- Integracion con GitHub mediante Poll SCM.
- Credenciales de MySQL almacenadas en Jenkins y usadas con `withCredentials`.
- Imagen personalizada de Jenkins con CLI de Docker y Compose (`Dockerfile.jenkins`).
- Pruebas de extremo a extremo (health, POST y GET) sobre los contenedores.

### Fixed
- Verificacion de la comunicacion app-MySQL mediante `docker compose exec`.
- Aplicacion manual del esquema de base de datos dentro del pipeline.

## [1.0.0] - 2026-11-21

### Added
- Aplicacion REST con Node.js, Express y MySQL.
- `Dockerfile` de la aplicacion y `docker-compose.yml` con los servicios `app` y `mysql`.
- Esquema inicial de la base de datos (tabla `personas`).
- Workflow inicial de GitHub Actions.
- Documentacion inicial en `README.md`.
