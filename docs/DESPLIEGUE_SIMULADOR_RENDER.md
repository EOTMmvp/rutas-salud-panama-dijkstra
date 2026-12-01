# PUBLICACIÓN DEL SIMULADOR PYTHON EN RENDER

## OBJETIVO
Este paquete publica la MISMA aplicación Python del proyecto como un servicio web.
NO reemplaza la landing page de Vercel ni modifica el trabajo previo de GitHub.

### Contenido del ZIP
- `src/rutas_salud_panama_floyd.py`: mismo código entregado con ajustes mínimos de alojamiento público.
- `render.yaml`: instrucciones para crear un Web Service gratuito en Render.
- `docs/DESPLIEGUE_SIMULADOR_RENDER.md`: esta guía.

### Antes de subir los archivos
Trabaja sobre la rama nueva `despliegue-simulador-python-render` de tu repositorio ya existente.
Copia el archivo nuevo `src/rutas_salud_panama_floyd.py` SOBRE el archivo del mismo nombre dentro de `src`.
Copia `render.yaml` a la RAÍZ del repositorio (al lado de `README.md`).
Copia esta guía a `docs/` si deseas.
NO copies ni elimines `.git`, y NO elimines los experimentos anteriores.

### Comprobación en Windows antes del commit
Desde la raíz del repositorio, en PowerShell:
```
python src/rutas_salud_panama_floyd.py --autotest
```
Debe finalizar con `40/40 pruebas correctas`.
El modo local es idéntico al anterior y se inicia con `INICIAR_RUTAS.bat`.

### GitHub Desktop
1. Selecciona rama `despliegue-simulador-python-render` (créala desde `main`).
2. Verifica los archivos cambiados.
3. Commit: `feat: preparar simulador Python para despliegue público en Render`.
4. `Publish branch` o `Push origin`.
5. En GitHub, abre Pull Request hacia `main`, verifica tests, haz Merge.

### Render: configuración automática por Blueprint
1. Abre https://dashboard.render.com/ (registrate con GitHub).
2. Ve a `New` > `Blueprint`.
3. Vincula `EOTMmvp/rutas-salud-panama-dijkstra`, rama `main`.
4. Render debe encontrar `render.yaml` en la raíz.
5. Revisa que sea `Web Service`, `Python`, plan `Free` y nombre `rutas-salud-panama-simulador`.
6. Aprueba la creación; cuando indique `Live`, visita la dirección HTTPS que asignó Render.
7. Comprueba primero el mapa, luego la opción `Comparar Dijkstra, BFS y Floyd-Warshall`.

### Render: alternativa manual (New > Web Service)
Repositorio: `EOTMmvp/rutas-salud-panama-dijkstra`
Branch: `main`
Runtime: `Python`
Build Command: `python src/rutas_salud_panama_floyd.py --autotest`
Start Command: `python -u src/rutas_salud_panama_floyd.py --host 0.0.0.0 --port $PORT --no-browser`
Variable de entorno: `RUTAS_PUBLIC_MODE=1`
Health Check Path: `/health`
Plan: `Free`.

### Advertencias y diferencias respecto a la versión local
- El usuario final no instala Python; Render lo ejecuta en su servidor.
- La demo pública no permite guardar globalmente cambios manuales de coordenadas. Esta protección evita que visitantes alteren los datos de otros.
- Se permiten hasta 2 cálculos opcionales simultáneos para proteger recursos de la demo.
- El mapa y las pruebas de grafos funcionan incluso si Overpass está caído; las pruebas de calles que consultan Overpass pueden fallar igual que localmente.
- OSRM y OpenStreetMap son servicios externos, NO datos de tráfico en tiempo real.
- Los archivos temporales en Render Free pueden desaparecer al reiniciarse el servicio.
- En Render Free la aplicación puede suspenderse tras 15 minutos de inactividad; la primera visita después de ese período puede tardar en cargar.
- `onrender.com` es el dominio público; nunca compartas `127.0.0.1:xxxx`.
- Este servidor de biblioteca estándar está orientado a una DEMOSTRACIÓN ACADÉMICA de tráfico limitado. Para uso público masivo, migrar a un servidor de aplicaciones más robusto y añadir límites y observabilidad.

### Enlace desde Vercel
Cuando Render esté en estado `Live`, copia su URL real.
En la landing de Vercel (carpeta `site`), añade un enlace `Abrir simulador interactivo` con esa URL HTTPS.
No hagas cambios en Vercel hasta comprobar que la URL de Render funciona.

### Comprobación de producción
- `https://<tu-host-render>/health` debe devolver un objeto JSON con `status: ok`.
- La raíz debe mostrar el mapa completo.
- El botón `Comparar Dijkstra, BFS y Floyd-Warshall` debe mostrar la tabla.
- La descarga JSON del laboratorio debe funcionar.
- La ruta OSM puede depender de disponibilidad de Overpass y no es condición para aprobar el despliegue.
