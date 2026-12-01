## CI (GitHub Actions)
- Cada PR corre `.github/workflows/ci.yml`, que usa el CI compartido de `DieegoF/diegodev-ci`.
- Un PR no está terminado hasta que el CI esté en verde. Si falla, leé el log del paso que falló, corregí, pusheá y repetí hasta que pase. Recién ahí pasale a Diego el link de la vista previa.
- Si tocás lógica que maneja plata, precios, pedidos o permisos, sumá o actualizá un test.
- No desactives reglas de lint ni borres tests para que el CI pase: arreglá la causa.
- Antes de cerrar una tarea: `npm run check` (o el equivalente del stack) sin errores.
