# Bienvenida/o a la wiki del bot!

## 1. Configurando el bot.

El bot cuenta con un archivo `config.json` que contiene la configuración inicial, esta es totalmente custom y va a depender de las funcionalidades que se le hayan agregado a este.
Las keys que se usen variarán según la o las directivas que se quieran ejecutar, sin embargo hay 3 keys que deberían ser comunes:
* `channel`: El canal a enviar los mensajes del bot.
* `directives`: Las directivas a ejecutar.
* `teamMembers`: Relación nombre de github-ID de Slack. Esto es para generar menciones en los mensajes.

Además el bot consume 3 variables de entorno, que son **obligatorias** para el funcionamiento del mismo: 
* `GITHUB_API_URI`: la url a la API v4 de github.
* `GITHUB_AUTH_TOKEN`: El token de github ([cómo obtenerlo [en inglés]](https://help.github.com/en/articles/creating-a-personal-access-token-for-the-command-line)). Se recomienda que el token tenga permisos de lectura sobre todo. Permisos de escritura no son recomendados a menos que una directiva lo requiera 
* `SLACK_BOT_TOKEN`: El token de tu bot de slack (cómo obtenerlo).

Usando como ejemplo la funcionalidad actual de notificador de PRs, este sería un archivo `config.json` valido:

```json
{
  "repositories": [
    "repo1-ejemplo",
    "repo2-ejemplo"
  ],
  "channel": "tu-canal-de-slack",
  "labelsToAvoid": ["label-a-filtrar"],
  "directives": ["PRReminder"],
  "teamMembers": {
    "Pepe Juan": "ULTNJDKSJ",
    "Mario Borges": "ULFLJGLSO"
  }
}

``` 

En este caso, las keys `repositories` y `labelsToAvoid` son usadas por la directiva `PRReminder`, aunque podrían ser usadas por otras directivas.

