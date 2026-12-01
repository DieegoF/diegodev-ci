# diegodev-ci

CI compartido de todos los proyectos de diegodev. Los workflows viven acá una sola vez y cada proyecto los llama: si se mejora algo, se mejora para todos.

## Workflows

| Workflow | Para qué | Pasos |
| --- | --- | --- |
| `node-web.yml` | Webs y apps en Node (Vite, React, Express) | instalar → lint → typecheck → tests → build → smoke |
| `dotnet-api.yml` | APIs en .NET | restore → formato → build → tests |

`node-web` corre los scripts de npm que el proyecto tenga (`lint`, `typecheck`, `test`, `build`, `smoke`) y avisa cuáles faltan. Con `require` se puede exigir que existan, con `skip` se saltean (por ejemplo un `test` que corre Cypress contra producción) y con `timeout-minutes` se da más tiempo a suites largas.

## Cómo sumar un proyecto

1. Copiá `plantillas/ci.yml` a `.github/workflows/ci.yml` del proyecto.
2. Sumá `plantillas/CLAUDE-ci.md` al `CLAUDE.md` del proyecto (la regla para el agente).
3. Copiá `plantillas/pull_request_template.md` a `.github/`.
4. En GitHub: proteger `main` exigiendo el check de CI.
5. En Railway / Vercel: que no deploye si el CI falla (Railway: **Wait for CI**).

## Versiones

Los proyectos usan `@v1`, que es la rama `v1` (estable). Se trabaja en `main` y, cuando un cambio está probado, se lleva a `v1`. Si un cambio obliga a tocar los proyectos, va a una rama `v2`.

## Flujo de trabajo

rama → PR → CI + vista previa → el agente corrige hasta que el CI esté en verde → Diego prueba la vista previa → merge → deploy.

## Proyectos conectados

| Proyecto | Repo | Workflow |
| --- | --- | --- |
| Haceme Precio | `DieegoF/haceme-precio` | node-web |
| Design GR | `DieegoF/design-gr-landing` | node-web |
| diegodev.com.ar | `DieegoF/diegooo-dev` | node-web (chequeo de sitio estático) |
| Godiegodev | `DieegoF/goQR` | node-web |
| DeliFast | `DieegoF/DeliFast.API` | dotnet-api (backend) + node-web (`delivery-front`) |
