<p align="center">
  <a href="http://nestjs.com/" target="blank"><img src="https://nestjs.com/img/logo-small.svg" width="120" alt="Nest Logo" /></a>
</p>

# NestJS - Pokedex API

1. Clonar el repositorio
2. Ejecutar
``` 
pnpm install
```
3. Tenes Nest CLI instalado de forma global
```
npm i -g @nestjs/cli
```
4. Levantar la base de datos
```
docker-compose up -d
```
5. Clonar el archivo __.env.template__ y renombrarlo a __.env__
6. LLenar las valiables de entorno definidas en el archivo __.env__
7. Levantar la aplicacion en modo desarrollo
```
pnpm run start:dev
```
8. Reconstruir la base de datos con el seed
```
http://localhost:3000/api/v2/seed
```
## Stack Usado
* MongoDB
* NestJS