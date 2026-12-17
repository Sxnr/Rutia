<h1 align="center">Rutia</h1>

<p align="center">
  <b>Rutas turísticas por Santiago en segundos, armadas según tu tiempo, presupuesto e intereses.</b>
</p>

<p align="center">
  <a href="https://youtu.be/qMhTEmsm-T8">Video (1:09)</a> ·
  <a href="https://github.com/Sxnr/Rutia/releases/latest">APK Android</a> ·
  <a href="./docs/hito-2/API.md">API</a> ·
  <a href="./docs/hito-3/documentacion-final.pdf">Documentación final</a>
</p>

<p align="center">
  <a href="https://github.com/Sxnr/Rutia/actions/workflows/pruebas.yml"><img src="https://github.com/Sxnr/Rutia/actions/workflows/pruebas.yml/badge.svg" alt="Pruebas"></a>
  <a href="https://github.com/Sxnr/Rutia/actions/workflows/apk-android.yml"><img src="https://github.com/Sxnr/Rutia/actions/workflows/apk-android.yml/badge.svg" alt="APK Android"></a>
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white" alt="Python 3.12">
  <img src="https://img.shields.io/badge/FastAPI-SQLAlchemy%202-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/React%20Native-Expo%2057-61DAFB?logo=expo&logoColor=black" alt="React Native con Expo">
</p>

<p align="center"><sub>Proyecto universitario terminado (INGT1003, Universidad Mayor, noviembre de 2026). Queda publicado como muestra; no está en desarrollo activo.</sub></p>

---

## Qué es

Para el turista de larga distancia al que le cuesta decidir qué visitar en Santiago entre tantas alternativas,
Rutia entrega en segundos una ruta con pocos lugares, elegidos según su tiempo, presupuesto e intereses. La
ruta se puede recalcular, guardar y marcar como visitada, en español o en inglés.

El proyecto se hizo en tres hitos: propuesta y prototipo web, API con base de datos, y app móvil publicada.

## Pruébalo

* **Video:** el [video promocional (1:09)](https://youtu.be/qMhTEmsm-T8) muestra la app real de punta a punta.
* **App Android:** descarga `rutia-v1.0.0.apk` del [último release](https://github.com/Sxnr/Rutia/releases/latest)
  y entra con el usuario de prueba (ficticio) `demo@rutia.test` / `rutia-demo-2026`. Por ejemplo: 4 horas,
  $15.000, Museos y Restaurantes → 4 lugares, 3 h 49 min y $4.590.
* **API:** `https://rutia-api.onrender.com/api/v1` ([estado](https://rutia-api.onrender.com/api/v1/health)).
  Corre en planes gratuitos de Render y Supabase, así que puede tardar en despertar o estar apagada; en ese caso
  el video y el [manual](./docs/hito-3/manual.md) muestran el recorrido.

## Equipo

* **Francisco Carrera** ([@Sxnr](https://github.com/Sxnr))
* **Gerzon Toro** ([@gerzontoro](https://github.com/gerzontoro))

## Stack

| Capa | Tecnología | Carpeta |
|---|---|---|
| Backend (API) | Python + FastAPI + SQLAlchemy | [`backend/`](./backend) |
| Base de datos | PostgreSQL (alojado en Supabase) | [`db/`](./db) |
| App móvil | React Native + Expo (SDK 57), APK de Android | [`mobile/`](./mobile) |
| Publicación | Backend en Render (HTTPS) + APK en los releases de GitHub | [`render.yaml`](./render.yaml) |

Arquitectura: **monolito en tres capas** (presentación → negocio → datos).

## Estructura

```
backend/
  app/
    presentation/   Capa de presentación: routers (HTTP), schemas (validación), manejo de errores
    business/       Capa de negocio: generador de rutas y reglas de cada recurso
    data/           Capa de datos: modelos SQLAlchemy y repositorios (únicos con consultas)
    core/           Configuración, conexión, idiomas y errores de dominio
  scripts/          Crear la base y cargar o validar el catálogo
  tests/            Pruebas con pytest
db/
  schema.sql        Script de creación de la base
  modelo-datos.md   Diagrama entidad-relación y explicación de cada tabla
  catalogo/         lugares.csv + fotos con licencia libre
postman/            Colección y entorno para probar la API
mobile/             App móvil con Expo (Hito 3): pantallas, estado y cliente HTTP
docs/
  hito-1/           Propuesta, láminas, diagramas y anexos del Hito 1
  hito-2/           Tabla de la API, documento técnico y láminas
  hito-3/           Video promocional y documentación final
prototipo-web/      Prototipo navegable del Hito 1 (React + Vite)
```

## Correrlo en local

### Requisitos

* **Python 3.12 o superior** (`python3 --version`)
* Una base **PostgreSQL**: el proyecto de Supabase del equipo o un PostgreSQL local
* **Git**

### 1. Clonar e instalar

```bash
git clone https://github.com/Sxnr/Rutia.git
cd Rutia/backend

python3 -m venv .venv
source .venv/bin/activate          # Windows (PowerShell): .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Configurar la conexión

El archivo de configuración va en la **raíz** del repositorio, no dentro de `backend/`:

```bash
cd ..                              # volver a la raíz del repositorio
cp .env.example .env               # Windows: copy .env.example .env
cd backend
```

Abre el `.env` de la raíz y completa `DATABASE_URL`:

* **Supabase:** en el proyecto, *Connect* → *Session pooler* → copia la cadena (puerto 5432), reemplaza `[YOUR-PASSWORD]` por la contraseña de la base y agrega `?sslmode=require` al final. Usa el *Session pooler* y no la conexión directa, porque la directa solo funciona con IPv6.
* **PostgreSQL local:** `postgresql://usuario:clave@localhost:5432/rutia`

Si la contraseña tiene `@`, `:`, `/`, `#` o `?`, escríbelos codificados (por ejemplo, `@` se escribe `%40`).

### 3. Crear la base y cargar el catálogo

```bash
python -m scripts.crear_base       # BORRA y crea las tablas, y carga db/catalogo/lugares.csv
```

Si solo cambió el catálogo, no hace falta borrar nada: `python -m scripts.cargar_catalogo` actualiza los lugares existentes y agrega los nuevos.

### 4. Levantar el servicio

```bash
uvicorn app.main:app --reload
```

* API: http://localhost:8000/api/v1/health → `{"estado":"ok","base_de_datos":"ok"}`
* Documentación interactiva: http://localhost:8000/docs

Para que un celular en la misma red wifi vea el backend: `uvicorn app.main:app --host 0.0.0.0 --port 8000`, y en el `.env` cambia `PUBLIC_BASE_URL` por la IP del notebook.

### 5. Probar

**Postman:** importa `postman/Rutia.postman_collection.json` y `postman/Rutia.postman_environment.json`, y elige el entorno *Rutia local*. La carpeta **Demo** tiene las peticiones de la presentación en orden: crear, leer, actualizar y borrar un lugar, y luego comprobar el borrado. Las carpetas *Rutas y usuarios*, *Visitas* y *Cuenta* se ejecutan en ese orden.

**Pruebas automáticas:**

```bash
pytest                             # pruebas del generador de rutas (no necesitan base)
```

Las pruebas de la API completa necesitan una base **aparte**, porque la borran en cada ejecución. Agrega al `.env` una línea `TEST_DATABASE_URL=...` que apunte a un PostgreSQL local o a un segundo proyecto de Supabase, y vuelve a correr `pytest`. Nunca uses la base de la demo.

## API

Tabla completa de rutas, parámetros, códigos de estado y ejemplos en **[docs/hito-2/API.md](./docs/hito-2/API.md)**.

| Recurso | Rutas |
|---|---|
| Lugares (CRUD) | `GET/POST /api/v1/lugares` · `GET/PUT/DELETE /api/v1/lugares/{id}` |
| Rutas guardadas (CRUD) | `POST /api/v1/rutas` · `GET/PUT/DELETE /api/v1/rutas/{id}` · `GET /api/v1/usuarios/{id}/rutas` |
| Generar y recalcular ruta | `POST /api/v1/rutas/generar` · `POST /api/v1/rutas/recalcular` |
| Usuarios (CRUD) | `POST /api/v1/usuarios` · `POST /api/v1/usuarios/login` · `GET/PUT/DELETE /api/v1/usuarios/{id}` · `POST /api/v1/usuarios/{id}/datos` |
| Visitas | `POST/GET /api/v1/usuarios/{id}/visitas` · `DELETE /api/v1/visitas/{id}` |

- **Idioma:** todas las respuestas salen en español o en inglés según la cabecera `Accept-Language`.
- **Códigos de error:** los errores de formato responden **400** y las reglas de negocio no cumplidas, **422**.
- **Ley 21.719:** los usuarios pueden ver, corregir, descargar y eliminar sus datos; corregir, descargar y eliminar piden la contraseña.

## Catálogo de lugares

Los lugares viven en [`db/catalogo/lugares.csv`](./db/catalogo/lugares.csv) y sus fotos en `db/catalogo/fotos/`. Para revisar el CSV sin base de datos:

```bash
cd backend && python -m scripts.cargar_catalogo --validar
```

Las fotos provienen de Wikimedia Commons con licencias libres; autoría y licencia en [CREDITS.md](./CREDITS.md).

## Limitaciones conocidas

* **Sin tokens de sesión.** El login verifica la contraseña, pero el cliente envía `usuario_id` en cada petición. Para corregir, descargar o eliminar los datos de una cuenta se pide la contraseña. El siguiente paso es un token firmado.
* **El límite de intentos vive en la memoria del servidor:** 5 contraseñas incorrectas en 15 minutos. Se reinicia si el servidor se reinicia.
* **El costo y el horario se verificaron a mano** y pueden cambiar; cada lugar guarda su fuente y la fecha de verificación.
* **Las coordenadas de los lugares son aproximadas** (3 decimales, unos 100 m). Afinarlas con OpenStreetMap mejora el cálculo de los traslados.
* **El tiempo de traslado es una estimación** a pie: línea recta × 1,3 a 4 km/h, unos 19,5 minutos por km. No es una ruta real por calles.
* **La app es solo Android y solo vertical**, y se instala desde el release, fuera de Google Play. Más detalle en la sección 10 de la [documentación final](./docs/hito-3/documentacion-final.pdf).

## App móvil para desarrollo

Para usar la app basta el APK (ver [Pruébalo](#pruébalo)). Para modificarla, con el backend levantado con `--host 0.0.0.0`:

```bash
cd mobile
npm install
npx expo start                     # en Android, escanea el QR con Expo Go (misma red wifi)
```

Detalle, estructura y pendientes en [mobile/README.md](./mobile/README.md).

## Prototipo web (Hito 1)

```bash
cd prototipo-web
npm install
npm run dev                        # http://localhost:5173  ·  ?debug=1 muestra el recorrido por capas
```

* Deploy: https://rutia-prototipo.netlify.app/
* [Video de la demo (MP4)](./docs/hito-1/anexos/video/demo-rutia.mp4)

## Documentos

🎬 **[Mira el video promocional de Rutia (1:09)](https://youtu.be/qMhTEmsm-T8)**

* Hito 1: [Propuesta (PDF)](./docs/hito-1/propuesta.pdf) · [Láminas (PDF)](./docs/hito-1/presentacion.pdf) · [Arquitectura técnica](./docs/hito-1/arquitectura-tecnica.png) · [Arquitectura de información](./docs/hito-1/Arquitectura-informacion.png)
* Hito 2: [Tabla de la API](./docs/hito-2/API.md) · [Modelo de datos](./db/modelo-datos.md) · [Documento técnico (PDF)](./docs/hito-2/documento-tecnico.pdf) · [Láminas (PDF)](./docs/hito-2/presentacion.pdf)
* Hito 3: [Documentación final (PDF)](./docs/hito-3/documentacion-final.pdf) · [Video promocional en YouTube (1:09)](https://youtu.be/qMhTEmsm-T8) · [copia en MP4](./docs/hito-3/video-promocional.mp4) · [Manual de uso e instalación](./docs/hito-3/manual.md) · [Plan y resultados de QA](./docs/hito-3/qa.md)
