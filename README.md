# FleetProof — Landing Page

Sitio público de BLIP para presentar FleetProof, sus planes, beneficios y videos del equipo y producto. La landing dirige a la aplicación; no contiene el backend ni una base de datos.

## Repositorios

- `fleetproof-website`: esta landing, HTML, CSS y JavaScript.
- `fleetproof-webapp`: frontend de la aplicación, Vue.
- `fleetproof-platform`: API de negocio, ASP.NET Core y PostgreSQL.
- `fleetproof-report`: informe y evidencias del curso.
- `fleetproof-mock-platform`: API simulada histórica; no es el backend de producción.

## Ejecutar localmente

Desde esta carpeta:

```sh
python3 -m http.server 5500 --bind 127.0.0.1
```

Abrir http://127.0.0.1:5500. No requiere instalar dependencias. Los botones conservan el destino público configurado en JavaScript.

## Estructura

- `index.html`: contenido, planes y videos.
- `css/`: estilos y adaptación a pantallas.
- `js/`: interacción, idioma y navegación a la aplicación.
- `assets/`: imágenes y recursos visuales.
- `VERSION`: versión publicada de la landing.

## Versión y flujo

Landing: **v4.0.0**. Los cambios se preparan en `feature/sprint4/...`, se revisan en `develop` y después se integran en `main`. Ejecutar localmente no publica cambios.

La landing no procesa pagos. La selección de un plan dirige al flujo de la aplicación; la activación actual utiliza una confirmación de pago simulada.
