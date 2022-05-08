# Nest Cli

La CLI de [Nest](https://docs.nestjs.com/cli/overview) es una herramienta de interfaz de línea de comandos que le ayuda a inicializar, desarrollar y mantener sus aplicaciones Nest. Asiste de múltiples maneras, incluyendo el andamiaje del proyecto, sirviéndolo en modo de desarrollo, y construyendo y empaquetando la aplicación para su distribución en producción. Incorpora patrones de arquitectura de mejores prácticas para fomentar aplicaciones bien estructuradas

### Instalación

```
$ npm install -g @nestjs/cli
```

### Nest generate

Para ayudarnos a generar la estructura del proyecto se puede hacer uso de nest cli y el comando generate, además de este comando existen muchos mas que pueden resultar de utilidad y se detallan en la [documentación](https://docs.nestjs.com/cli/usages) de nestjs.

Si lo que se va a generar es un recurso compartido para la app móvil y web generelo dentro de la carpeta `src/api` , caso contrario si es un recurso solo web realícelo en la carpeta `src/adminUI`

```
$ cd src/api
$ nest g res <nombre-del-recurso>
```

Ejemplo:




![Peek 2022-05-08 00-27](https://user-images.githubusercontent.com/51431102/167283191-0010b8ba-7486-45c1-8cd9-c2670fd0fb38.gif)

