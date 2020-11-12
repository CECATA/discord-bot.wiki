Existen dos formas de contribuir al proyecto:
* Realizar una solicitud de nueva funcionalidad o comando en la sección de [issues](https://github.com/CECATA/discord-bot/issues).
* Desarrollar una funcionalidad en el código fuente y realizar un [pull request](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/about-pull-requests).

# Realizar solicitud
* Ir a la sección de [issues](https://github.com/CECATA/discord-bot/issues) de este [repositorio](https://github.com/CECATA/discord-bot) y crear un nuevo `issue`.
* Darle un título que resuma el nuevo `comando/funcionalidad`.
* Explicar en el `cuerpo` como es que funciona el nuevo `comando` y si es que es que requiere, uno o más ejemplos.
* Otorgarle una `etiqueta` o `label` de `enhancement` al `issue`.
* Enviar tu solicitud.

# Desarrollar una funcionalidad
* Realizar un [fork](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/fork-a-repo) al [repositorio](https://github.com/CECATA/discord-bot).
* Clonar el repositorio a tu entorno local
```bash
$ git clone https://github/<username>/discord-bot.git
```
* Ir al directorio e instalar las dependencias de `nodejs`.
```bash
$ cd discord-bot
$ npm install
```
* Para agregar el nuevo comando, se tendrá que hacer en la carpeta de `commands` y el nombre del archivo deberá ser `<nombre-de-comand>.js`, siguiendo la convención de [cammel case](https://en.wikipedia.org/wiki/Camel_case). El comando se agregará automáticamente. A continuación se muestra un esquema del código.
```js
module.exports = {
  name: '<nombre-de-comando>',
  description: '<descripcion-del-comando',
  execute(message, args) {
    //TODO
  }
}
```
* Cuando se termine de desarrollar la funcionalidad, realizar un [pull request](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request-from-a-fork) en un nuevo `branch` e indicando a qué `issue` se le referencia.

En caso se tenga que testear el bot, puede seguir esta [guía](https://discordjs.guide/preparations/setting-up-a-bot-application.html#creating-your-bot) para poder agregarlo a un servidor privado.
Para el desarrollo del bot se usa la libraría [discord.js](https://www.npmjs.com/package/discord.js). 

## Documentación
* [Discord.js](https://discord.js.org/?source=post_page---------------------------#/docs/main/stable/general/welcome).
* [Discord.js Guide](https://discord.js.org/?source=post_page---------------------------#/docs/main/stable/general/welcome).
