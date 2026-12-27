# Skills de la familia

**lista-del-super**: mandás fotos de la heladera y la alacena y te dice qué falta comprar.

## Instalar en Claude

En claude.ai/plugins: Add > Add marketplace, pegar la dirección de este repositorio e instalar `lista-del-super`. Activar "Sync automatically" para recibir los cambios.

## Instalar en Codex

    codex plugin marketplace add USUARIO/skills-familia

Después, instalar `lista-del-super` desde la lista de plugins. Para recibir cambios:

    codex plugin marketplace upgrade

## Cambiar la lista

Editar la sección "Lista básica" de `plugins/lista-del-super/skills/lista-del-super/SKILL.md` y subir el número de `version` en `plugin.json` y `.codex-plugin/plugin.json`, dentro de `plugins/lista-del-super`.
