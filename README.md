# Firecrawl self-hosted (servicio para Analytiko)

Levanta **Firecrawl** localmente como servicio independiente, para **no depender
de `api.firecrawl.dev` ni de su API key**. Lo enciendes/apagas cuando quieras y el
backend de Analytiko lo consume por HTTP.

> **Qué hace Firecrawl y qué NO.** Firecrawl es el *motor* que va a internet,
> descarga y limpia páginas (navegador real, JS, proxies). **No** razona ni
> estructura: eso lo hace nuestro asistente (OpenRouter) en el backend. Son
> complementarios: Firecrawl trae el contenido crudo → el asistente lo organiza
> en nodos del grafo.

> **Importante:** Firecrawl se levanta con **su propio `docker-compose.yaml`** (el
> del repo que clonas), no con uno escrito por nosotros. Su stack actual usa un
> *harness* + **Redis + RabbitMQ + Postgres (nuq-postgres) + Playwright**, y ellos
> lo mantienen al día. Nosotros solo **añadimos SearXNG** (buscador para `/search`)
> con `firecrawl/docker-compose.yml`, conectándolo a su red.

---

## 1. Requisitos

- Docker + Docker Compose. **OJO:** el stack es pesado (Postgres + RabbitMQ +
  Playwright/Chromium). Da varios GB de RAM a Docker.
- Git.

## 2. Instalación

```bash
cd firecrawl

# 1) Clona el código fuente de Firecrawl (queda gitignored)
git clone https://github.com/firecrawl/firecrawl firecrawl-src

# 2) Crea el .env del upstream con nuestros valores (sin auth + SearXNG)
cp .env.example firecrawl-src/.env

# 3) Levanta Firecrawl con SU compose (crea la red firecrawl_backend)
cd firecrawl-src
docker compose up -d --build

# 4) Levanta SearXNG (nuestro add-on), unido a la red de Firecrawl
cd ..
docker compose up -d
```

Comprueba que responde:

```bash
# scrape (no necesita SearXNG):
curl -X POST http://localhost:3002/v1/scrape \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://firecrawl.dev"}'

# search (necesita SearXNG arriba):
curl -X POST http://localhost:3002/v1/search \
  -H 'Content-Type: application/json' \
  -d '{"query":"padrino lopez","limit":5}'
```

## 3. Conectar Analytiko a esta instancia

En el `app.config` que carga tu backend (en `npm run dev` es
**`back/src/app.config`**; en Docker es `docker/local/app.config`) añade:

```ini
[Firecrawl]
base_url=http://localhost:3002
api_version=v1
; sin FIRECRAWL_API_KEY: la instancia self-hosted corre con USE_DB_AUTHENTICATION=false
```

O por variables de entorno (equivalente): `FIRECRAWL_BASE_URL=http://localhost:3002`,
`FIRECRAWL_API_VERSION=v1` (y NO definir `FIRECRAWL_API_KEY`).

El backend detecta que la base **no** es la nube oficial y **no** envía
`Authorization`. Reinicia el backend y prueba la búsqueda/scrape desde el grafo.

> **`api_version`:** la nube usa `v2`; el self-hosted expone `v1`. Si tu versión
> clonada también sirve `v2`, puedes usarlo. El helper del backend tolera ambos.

## 4. Búsqueda vs Scrape

| Flujo | ¿Funciona self-hosted? | Requiere |
|-------|------------------------|----------|
| **Scrape de URL** (`/v1/scrape`) | Sí, directo | playwright (incluido en su compose) |
| **Búsqueda web** (`/v1/search`)  | Sí | **SearXNG** (nuestro add-on) con `formats: [json]` |

## 5. Limitaciones del self-hosted (vs nube)

- Es la versión open source: **sin "fire-engine"** (anti-bot avanzado, proxies,
  stealth). En sitios pesados/protegidos por JS rinde peor que la nube.
- La **búsqueda** depende de SearXNG y de los engines que habilites (Google puede
  ratelimitear; añade más engines en `searxng/settings.yml`).
- Stack pesado (Postgres + RabbitMQ + Chromium). No es ligero como `service_data_sepc`.

## 6. Apagar

```bash
cd firecrawl &&         docker compose down        # SearXNG
cd firecrawl-src &&     docker compose down        # Firecrawl (añade -v para borrar datos)
```

## 7. Si la API o el worker fallan

El stack y sus requisitos los define el upstream; consulta su guía de self-hosting
y los issues de su repo. Errores típicos:
- *"Neither Docker nor Podman found"* / problemas con `nuq-postgres`: asegúrate de
  estar usando **su** `docker-compose.yaml` (no uno propio) y que los servicios
  `nuq-postgres` y `rabbitmq` estén `healthy` (`docker compose ps`).
- `/search` devuelve vacío o error: revisa que SearXNG esté arriba, en la red
  `firecrawl_backend`, y con `json` habilitado en `searxng/settings.yml`.
