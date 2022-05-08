 # Pasos
Una vez añadido los cambios realizados al árbol de trabajo con el comando `git add .` se procede a generar el commit.

Para generar un commit con la guía del proyecto se emplea el comando 
```
$ npm run commit
```
Y se procede a rellenar el cuestionario que se muestra en consola 

![test](https://user-images.githubusercontent.com/51431102/167283302-23d035b3-0bd7-465c-9f69-0ca210173797.gif)

Una vez completado el cuestionario con ayuda de [Husky](https://www.npmjs.com/package/husky) se corre el pre-commit que ejecutan los test `npm run test` y el check del lint `npm run lint:check`. En caso de que falle algún test revise su código y vuelva a ejecutar el comando, si falla el lint puede emplear el comando `npm run lint:fix` para tratar de arreglar los problemas de lint de forma automática de no solucionarse el problema arregle los errores de forma manual y vuelva a ejecutar el comando `npm run commit`
