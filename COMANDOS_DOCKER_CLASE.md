# Comandos Docker Para Esta Clase

Este archivo resume los comandos que necesitas usar en esta practica y para que sirve cada uno.

Tambien aclara varias dudas que fueron apareciendo durante el proceso.

## 1. Idea clave antes de los comandos

En tu `docker-compose.yml` hay dos formas de obtener una imagen:

### Opcion A: construirla desde tu codigo

Eso pasa cuando el servicio tiene:

```yml
build:
  context: ./carpeta-del-proyecto
```

En este proyecto ocurre con:

- `ms-character`
- `ms-torneo`

Eso significa:

- Docker toma tu codigo fuente
- lee el `Dockerfile`
- construye una imagen local

### Opcion B: usar una imagen ya existente

Eso pasa cuando el servicio tiene:

```yml
image: mysql:8.4
```

En este proyecto ocurre con:

- `mysql-db`

Eso significa:

- Docker no construye MySQL desde tu codigo
- Docker usa una imagen ya hecha
- normalmente la descarga si no existe localmente

## 2. Duda sobre MySQL y XAMPP

Antes:

- tu proyecto se conectaba a MySQL de XAMPP en tu maquina local
- por eso en local usabas `localhost:3306`

Ahora:

- `dbz_ms_duoc` ya no usa tu MySQL de XAMPP para la version dockerizada
- ahora se conecta al contenedor `mysql-db`
- por eso dentro de Docker se usa:

```text
mysql-db:3306
```

Importante:

- para la version local sin Docker, todavia podrias seguir usando XAMPP si mantienes esa configuracion
- para la version con Docker Compose, la base de datos ya esta dockerizada

## 3. Comandos principales

### Ver las imagenes locales

```bash
docker images
```

Sirve para:

- listar las imagenes que ya existen en tu maquina
- comprobar si ya se construyo `ms-character` o `ms-torneo`

## 4. Construir imagenes

### Construir las imagenes del proyecto

```bash
docker compose build
```

Sirve para:

- construir las imagenes de los servicios que tienen `build`
- en este caso:
  - `ms-character`
  - `ms-torneo`

No hace esto:

- no levanta contenedores
- no deja la app corriendo
- no levanta MySQL como contenedor

## 5. Levantar contenedores

### Levantar todo en segundo plano

```bash
docker compose up -d
```

Sirve para:

- crear y levantar los contenedores
- levantar:
  - `mysql-db`
  - `ms-character`
  - `ms-torneo`

Si las imagenes ya existen:

- usa esas imagenes tal como estan

Riesgo:

- si cambiaste codigo y no reconstruiste, puedes levantar una imagen vieja

### Construir y levantar en un solo paso

```bash
docker compose up -d --build
```

Sirve para:

- reconstruir imagenes
- crear o recrear contenedores
- levantar todo junto

Este suele ser el comando mas practico cuando hiciste cambios.

## 6. Revisar si estan arriba

### Ver el estado de los servicios

```bash
docker compose ps
```

Sirve para:

- ver si los contenedores estan arriba
- ver puertos
- ver si MySQL esta healthy

Esperado:

- `mysql-db` `Up (healthy)`
- `ms-character` `Up`
- `ms-torneo` `Up`

## 7. Ver logs

### Ver logs de todo

```bash
docker compose logs -f
```

Sirve para:

- mirar todos los logs en tiempo real
- detectar errores de arranque

### Ver logs de un servicio especifico

```bash
docker compose logs -f ms-character
```

```bash
docker compose logs -f ms-torneo
```

```bash
docker compose logs -f mysql-db
```

Sirve para:

- diagnosticar problemas concretos de un contenedor

## 8. Probar con Postman

### Probar microservicio de personajes

Metodo:

- `GET`

URL:

```text
http://localhost:18080/api/characters
```

O por nombre:

```text
http://localhost:18080/api/characters/name/Goku
```

### Probar microservicio de torneo

Metodo:

- `POST`

URL:

```text
http://localhost:18081/api/tournament/register
```

Body:

```json
{
  "characterName": "Goku"
}
```

## 9. Bajar contenedores

### Bajar el stack

```bash
docker compose down
```

Sirve para:

- detener los contenedores
- eliminar los contenedores
- eliminar la red creada por Compose

No elimina:

- imagenes
- volumenes

### Bajar el stack y borrar volumenes

```bash
docker compose down -v
```

Sirve para:

- hacer todo lo de `down`
- eliminar tambien los volumenes del proyecto

En este caso:

- elimina el volumen de MySQL
- por tanto se pierde la data persistida de esa BD dockerizada

No elimina:

- las imagenes

## 10. Eliminar imagenes

### Borrar una imagen especifica

```bash
docker rmi nombre_imagen
```

Ejemplo:

```bash
docker rmi clase_ayudantia2-ms-character
docker rmi clase_ayudantia2-ms-torneo
```

Sirve para:

- borrar una imagen local

Importante:

- si hay contenedores usando esa imagen, primero debes hacer `docker compose down`

### Bajar contenedores y borrar imagenes locales del compose

```bash
docker compose down --rmi local
```

Sirve para:

- bajar contenedores
- eliminar imagenes construidas localmente por Compose

### Bajar contenedores, borrar imagenes locales y volumenes

```bash
docker compose down -v --rmi local
```

Sirve para:

- bajar el proyecto completo
- borrar volumenes
- borrar imagenes locales creadas por Compose

## 11. Si hago cambios en el codigo

Si cambias:

- Java
- `application.properties`
- `Dockerfile`
- `docker-compose.yml`

Entonces lo mas seguro es ejecutar:

```bash
docker compose up -d --build
```

Por que:

- guardar con `Ctrl+S` solo cambia tus archivos locales
- no actualiza automaticamente la imagen Docker

## 12. Cuando usar cada comando

### Caso 1: primera vez

```bash
docker compose up -d --build
docker compose ps
```

### Caso 2: no cambiaste nada, solo quieres volver a levantar

```bash
docker compose up -d
```

### Caso 3: cambiaste codigo o configuracion

```bash
docker compose up -d --build
```

### Caso 4: algo fallo y quieres revisar

```bash
docker compose ps
docker compose logs -f
```

### Caso 5: quieres apagar todo

```bash
docker compose down
```

### Caso 6: quieres resetear tambien la data de MySQL

```bash
docker compose down -v
```

## 13. Comandos recomendados para tu flujo de clase

Si vas a trabajar y probar durante la clase:

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f ms-character
```

Y despues probar en Postman:

- `GET http://localhost:18080/api/characters/name/Goku`
- `POST http://localhost:18081/api/tournament/register`

## 14. Resumen final

### `build`

- construye imagenes
- no levanta contenedores

### `up -d`

- levanta contenedores
- usa imagenes existentes

### `up -d --build`

- reconstruye y levanta
- suele ser el comando mas completo cuando hiciste cambios

### `down`

- apaga y elimina contenedores

### `down -v`

- apaga y elimina contenedores
- elimina volumenes
- en este caso borra la data de MySQL dockerizada
