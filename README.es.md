# Plugins de codecruz

[Web](https://codecruz.github.io/plugins/) · [English](README.md)

Catálogos de plugins de [codecruz](https://github.com/codecruz) para Claude Code
y Codex. Cada plugin vive en su propio repositorio.

## Claude Code

```
/plugin marketplace add codecruz/plugins
```

Después instala los que quieras y abre una sesión nueva, o ejecuta
`/reload-plugins`.

| Plugin | Qué hace | Instalación |
| --- | --- | --- |
| [langstats](https://github.com/codecruz/langstats) ([web](https://codecruz.github.io/langstats/)) | Registra los lenguajes en los que trabaja Claude y los publica en el README de tu perfil de GitHub. | `/plugin install langstats@codecruz` |
| [annotate](https://github.com/codecruz/annotate) ([web](https://codecruz.github.io/annotate/)) | Anota en el navegador la web que tienes en local y deja que Claude aplique las notas. También revisa el contraste y la paleta. | `/plugin install annotate@codecruz` |

## Codex

[Annotate](https://github.com/codecruz/annotate) permite dejar notas en una web
local para que Codex las aplique. Requiere Node.js 20 o posterior.

```sh
codex plugin marketplace add codecruz/plugins
codex plugin add annotate@codecruz
codex plugin add langstats@codecruz
```

En una sesión nueva, invoca `$annotate:annotate` y pide a Codex que abra una sesión de
anotación para tu web local. Pulsa **Enviar a Codex** cuando termines.

[Langstats](https://github.com/codecruz/langstats) registra los lenguajes
editados con `apply_patch`. Requiere Python 3.9 o posterior. Revisa sus hooks
en `/hooks` y usa `$langstats:langstats` para configurarlo o ver las estadísticas.

## Licencia

MIT
