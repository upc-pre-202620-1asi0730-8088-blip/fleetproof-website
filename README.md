# FleetProof — Landing Page

Sitio público de BLIP que presenta FleetProof, sus planes de monitoreo, beneficios y videos del producto y del equipo. La landing dirige a la aplicación web; no contiene backend ni base de datos.

## Enlaces

- **Sitio publicado:** https://upc-pre-202620-1asi0730-8088-blip.github.io/fleetproof-website/
- **Aplicación web:** https://zesty-sorbet-f6d433.netlify.app/login
- **Informe del proyecto:** https://github.com/upc-pre-202620-1asi0730-8088-blip/fleetproof-report

## Contenido

- Propuesta de valor y llamada a la acción por segmento.
- Beneficios, planes de monitoreo y preguntas frecuentes.
- Videos About-the-Product y About-the-Team.
- Selector de idioma español e inglés.

## Repositorios del proyecto

- `fleetproof-website`: esta landing, HTML, CSS y JavaScript.
- `fleetproof-webapp`: frontend de la aplicación, Vue.
- `fleetproof-platform`: API de negocio, ASP.NET Core y PostgreSQL.
- `fleetproof-report`: informe y evidencias del curso.
- `fleetproof-mock-platform`: API simulada histórica; no es el backend de producción.

## Ejecutar localmente

```sh
python3 -m http.server 5500 --bind 127.0.0.1
```

Abrir http://127.0.0.1:5500. No requiere dependencias instaladas.

## Estructura

- `index.html`: contenido, planes y videos.
- `css/`: estilos y adaptación a pantallas.
- `js/`: interacción, idioma y navegación a la aplicación.
- `assets/`: imágenes y recursos visuales.
- `VERSION`: versión publicada de la landing.

## Versión

Landing **v4.0.0**. Los cambios se preparan en ramas `feature/sprint4/...`, se revisan en `develop` y luego se integran en `main`. La publicación es automática desde `main`.

La landing no procesa pagos: la selección de un plan dirige al flujo de la aplicación, donde la activación usa una confirmación simulada.
