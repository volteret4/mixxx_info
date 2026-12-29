# mixxx_info

Enciclopedia de tu carpeta de DJ: escanea tus canciones, las completa con datos de MusicBrainz, Discogs, Last.fm y Gemini (sello, créditos, samples) y las enseña en una web.

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/mixxx_info/)

## Instalación

```bash
git clone https://github.com/volteret4/mixxx_info.git && cd mixxx_info && cp .env.example .env
```

En `.env`, pon en `MIX` la carpeta con tus canciones (obligatoria) y las claves que tengas, y arranca:

```bash
docker compose up -d --build
```

Se abre en <http://localhost:8755>.

Los datos que genera (bases, cachés) se quedan en esta misma carpeta, fuera de git.

## Uso

Abre la web para explorar tu colección y crear playlists, que se guardan también como `.m3u` en `playlists/`. La API está en el puerto 8754.

La colección se escanea sola cada noche. Para hacerlo ahora:

```bash
docker compose exec mixxx-info python main.py update
```

Otras órdenes de `main.py`: `scan` (leer la carpeta), `enrich` (completar con las API), `ai-enrich` (completar con Gemini) y `query --artist "Daft Punk"` (consulta rápida).

## Actualizaciones automáticas

El `docker-compose.yml` trae su propia [Ofelia](https://github.com/mcuadros/ofelia), que lanza dentro del contenedor los mismos trabajos y a las mismas horas que en tumtumpa (formato con segundos: `seg min hora día mes día-semana`, hora de `TZ`, por defecto Europe/Madrid):

| Trabajo | Cuándo | Qué lanza |
|---|---|---|
| `mixxx-info-update` | `0 30 5 * * *` | `python main.py update` |

Para cambiar una hora, edita su etiqueta `ofelia.job-exec.<trabajo>.schedule` en `docker-compose.yml` y vuelve a hacer `docker compose up -d`. Para lanzarlo a mano: `docker compose exec <servicio> <orden>`. Para no tener actualizaciones automáticas: `docker compose stop ofelia`.

Esta Ofelia solo ve los contenedores de este repo (etiqueta `tumtumpa.ofelia`), así que puedes tener varios módulos instalados por separado sin que se pisen. Necesita el socket de Docker en solo lectura.
