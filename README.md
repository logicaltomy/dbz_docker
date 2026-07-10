# Docker y Microservicios con Spring Boot

Proyecto didactico creado para explicar Docker desde cero y entender el flujo completo de dockerizacion de microservicios Java/Spring Boot.

El repositorio no busca solo que el proyecto funcione, sino que sirva como apoyo para clases practicas, explicando que se crea, que se modifica y por que.

## Objetivo del proyecto

Mostrar paso a paso como pasar de una ejecucion local tradicional a una ejecucion dockerizada con multiples servicios.

Flujo que se trabaja en esta ayudantia:

`Postman -> ms_torneo -> Feign -> dbz_ms_duoc -> MySQL`

Ademas, el proyecto permite explicar:

- que es Docker
- que es una imagen
- que es un contenedor
- que hace un `Dockerfile`
- que hace `docker-compose.yml`
- por que dentro de Docker no se usa `localhost` para hablar entre microservicios
- como se conectan servicios por nombre dentro de una red Docker

## Estructura del repositorio

### Microservicios

- [dbz_ms_duoc](dbz_ms_duoc/README.md): microservicio de personajes con Spring Boot, JPA y MySQL.
- [ms_torneo](ms_torneo/README.md): microservicio de torneo que consume al microservicio de personajes usando OpenFeign.

### Archivos Docker

- [docker-compose.yml](/home/tomy/Downloads/clase_ayudantia2/docker-compose.yml): levanta MySQL, `ms-character` y `ms-torneo`.
- [dbz_ms_duoc/Dockerfile](/home/tomy/Downloads/clase_ayudantia2/dbz_ms_duoc/Dockerfile): construye la imagen del microservicio de personajes.
- [ms_torneo/Dockerfile](/home/tomy/Downloads/clase_ayudantia2/ms_torneo/Dockerfile): construye la imagen del microservicio de torneo.
- `dbz_ms_duoc/.dockerignore`
- `ms_torneo/.dockerignore`

## Arquitectura del proyecto

```text
[Postman]
    |
    v
[ms_torneo] --Feign--> [dbz_ms_duoc] --> [MySQL]
```

### `dbz_ms_duoc`

- Expone endpoints REST de personajes.
- Usa Spring Data JPA.
- Se conecta a MySQL.
- Tiene seeder inicial con personajes de DBZ.

Puerto interno:

- `8080`

Puerto publicado en Docker:

- `18080`

### `ms_torneo`

- Expone endpoint de inscripcion a torneo.
- Consume `dbz_ms_duoc` usando Feign Client.
- No usa base de datos propia.

Puerto interno:

- `8081`

Puerto publicado en Docker:

- `18081`

### `mysql-db`

- Usa imagen oficial `mysql:8.4`
- Crea la base `dbz_db`

Puerto interno:

- `3306`

Puerto publicado en Docker:

- `3307`

## Que se modifico para dockerizar

Para que el proyecto funcione tanto localmente como dentro de Docker, se hicieron estos cambios:

- Se parametrizaron los `application.properties` con variables de entorno.
- Se agregaron `Dockerfile` a ambos microservicios.
- Se agregaron `.dockerignore`.
- Se creo `docker-compose.yml`.
- Se ajusto la URL JDBC para MySQL 8 usando `allowPublicKeyRetrieval=true`.
- Se documentaron los archivos con comentarios explicativos para poder usarlos directamente en clases.

## Ejecucion con Docker

### 1. Construir y levantar todo

```bash
docker compose up -d --build
```

### 2. Verificar estado

```bash
docker compose ps
```

### 3. Probar en Postman

Microservicio de personajes:

- `GET http://localhost:18080/api/characters`
- `GET http://localhost:18080/api/characters/name/Goku`

Microservicio de torneo:

- `POST http://localhost:18081/api/tournament/register`

Body:

```json
{
  "characterName": "Goku"
}
```

## Notas utiles

- `docker compose down` baja y elimina contenedores y red.
- `docker compose down -v` tambien elimina el volumen de MySQL, por lo tanto borra la data persistida de esa BD dockerizada.
- Borrar imagenes no libera puertos si todavia hay contenedores corriendo.
- Los puertos los ocupan los contenedores en ejecucion, no las imagenes.

## Proposito academico

Este repositorio fue preparado como base para:

- ayudantias
- clases practicas
- demostraciones en vivo
- repaso del flujo completo de Docker en microservicios Spring Boot

No esta orientado a produccion, sino a aprendizaje guiado y comprension del flujo end-to-end.
