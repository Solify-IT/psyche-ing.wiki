# Configuración de ambiente de desarrollo

## Framework

Para el [framework que se va a utilizar](https://github.com/Solify-IT/psyche-ing/wiki/Technology-Stack), es necesario instalar las siguientes librerías:
* [Node.js v14.16.0](https://nodejs.org/es/download/)
* [PostgreSQL v13.2](https://www.postgresql.org/download/)

**Nota: Debe asegurarse que al instalarse, los ejecutables o archivos binarios de los anteriores estén dentro de las variables de entorno o el PATH del sistema operativo**

Una vez que se instaló lo anterior, deberá instalar Yarn. Yarn es una herramienta de gestión de dependencias de paquetes de JavaScript. Para este proyecto se utilizara Yarn.

[Instalación de Yarn](https://classic.yarnpkg.com/en/docs/install/)

Ya que se instaló Yarn, podrá clonar el repositorio y tanto en backend como en frontend podrá hacer
`yarn install`

dentro de la carpeta backend y frontend para poder así instalar todas las dependencias.

## Linting
Para la verificacion del cumpliemiento del estandar de codificación para así tener mejor calidad, se utilizara la herramienta de linting ESlint para verificar que se esté cumpliendo con los estándares dados. Para este proyecto, se utilizará la guía de estilo de Airbnb:

[Airbnb JavaScript](https://github.com/airbnb/javascript)

Esta dependencia ya está dentro de la configuración del proyecto dentro del archivo `.eslintrc.js`. Si desea ajustar alguna de las reglas de estilo o la configuración general del linting se puede hacer en ese mismo archivo.

Para ejecutar el linting manualmente, puede correr el comando:
`npx eslint . --ext .js,.jsx,.ts,.tsx`

Sin embargo, se recomienda tener una herramienta en el editor de texto o en el IDE para correr esto de forma automática al agregar y editar código.

## Dependencias
Las dependencias y sus versiones pueden cambiar durante el transcurso del proyecto. Si desea ver que dependencias tiene el proyecto o agregar alguna nueva, esta información se puede encontrar en el archivo `package.json`.

Si desea agregar una nueva dependencia al proyecto, esto se puede hacer con el comando [yarn add](https://classic.yarnpkg.com/en/docs/cli/add/)

## Herramientas recomendadas
Como editor de texto se recomienda utilizar [Visual Studio Code](https://code.visualstudio.com/) junto con las siguientes extensiones: 
* [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
* [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
* [Babel Javascript](https://marketplace.visualstudio.com/items?itemName=mgmcdermott.vscode-language-babel)
* [Color highlight](https://marketplace.visualstudio.com/items?itemName=naumovs.color-highlight)
* [Live Share](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare)
