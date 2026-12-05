# 🎬 Lunarr: Servidor de streaming multimedia autohospedado

[![GitHub](https://img.shields.io/badge/GitHub-lunarr--app%2Flunarr--go-181717?logo=github)](https://github.com/lunarr-app/lunarr-go)
[![Docker](https://img.shields.io/badge/Docker-sayem314%2Flunarr-2496ED?logo=docker)](https://hub.docker.com/r/sayem314/lunarr)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📋 Descripción general

**Lunarr** es un servidor multimedia autohospedado diseñado para gestionar bibliotecas de películas y series almacenadas en discos locales, SFTP o WebDAV. Escanea los archivos, los enriquece con metadatos de TMDb y los reproduce mediante streaming directo o transcodificación HLS bajo demanda. Incluye aplicaciones nativas para Android, iOS, tvOS y Android TV, con soporte para envío a Chromecast y AirPlay. La interfaz de administración permite gestionar usuarios, roles, bibliotecas compartidas, trabajos programados y claves de API. El proyecto está escrito en TypeScript con SvelteKit, se ejecuta sobre Node.js y Bun, y se distribuye como imagen Docker lista para producción.

## ✨ Características principales

- **Bibliotecas multiplataforma**: Soporte para fuentes locales, SFTP y WebDAV con escaneo automático, watchers en tiempo real para sistemas de archivos locales y rescaneos programados para remotos
- **Metadatos y descubrimiento**: Integración con TMDb para metadatos, recomendaciones personalizadas, filmografías, lista de seguimiento por usuario y marcadores de intro/recap/créditos vía TheIntroDB
- **Reproducción flexible**: Reproducción directa o transcodificación HLS bajo demanda con aceleración de hardware VAAPI (AMD/Intel) y QSV (Intel). Soporte para Chromecast, AirPlay y clientes nativos
- **Subtítulos sidecar**: Detección automática de subtítulos `.vtt` y `.srt` asociados por nombre base y sufijo de idioma, normalización a WebVTT para reproducción
- **Consola de administración**: Gestión de usuarios y roles, bibliotecas y compartición selectiva, monitor de trabajos, configuración de registro y transcodificación, claves de API, emparejamiento de dispositivos, shares de invitado y documentación OpenAPI
- **Seguridad y estabilidad**: Autenticación con better-auth, secreto `AUTH_SECRET` persistente para firmar tokens de reproducción y cifrar secretos almacenados, endpoint de salud para monitorización

## 📋 Requisitos del sistema

- Docker Engine y Docker Compose (recomendado) o entorno Node.js 24+ con Bun
- Volumen persistente para el directorio de datos (base de datos SQLite, listas de reproducción HLS, caché de segmentos, secreto de autenticación)
- Variable `AUTH_SECRET` de al menos 32 caracteres, estable entre reinicios
- Variable `ORIGIN` que coincida exactamente con la URL pública de acceso (esquema, host, puerto)
- FFmpeg en el sistema (incluido en la imagen Docker oficial con drivers VAAPI/QSV)
- Puertos 3000 (app) y opcionalmente 80/443 si se usa Traefik para HTTPS

## 🐳 Instalación

### Docker (línea de comandos)

Ejecución rápida con volumen de datos persistente y montaje opcional de medios locales en solo lectura. Reemplazar `/mnt/media` por la ruta real o eliminar la línea si solo se usan bibliotecas remotas.

```bash
docker run -d \
  --name lunarr \
  --restart unless-stopped \
  -p 3000:3000 \
  -e AUTH_SECRET=replace-with-a-random-secret-at-least-32-chars \
  -e ORIGIN=http://127.0.0.1:3000 \
  -v lunarr-data:/data \
  -v /mnt/media:/media:ro \
  sayem314/lunarr:latest
```

### Docker Compose con Traefik (HTTPS automático)

Archivo `docker-compose.yml` incluido en el repositorio. Requiere crear un archivo `.env` con `AUTH_SECRET` y `ORIGIN`, y ajustar dominio, email y ruta de medios en el compose. Traefik gestiona certificados Let's Encrypt.

```yaml
services:
  lunarr:
    image: sayem314/lunarr:latest
    container_name: lunarr
    restart: unless-stopped
    expose:
      - "3000"
    env_file:
      - .env
    volumes:
      - lunarr-data:/data
      - /mnt/media:/media:ro
    labels:
      - traefik.enable=true
      - traefik.http.routers.lunarr.rule=Host(`lunarr.example.com`)
      - traefik.http.routers.lunarr.entrypoints=websecure
      - traefik.http.routers.lunarr.tls.certresolver=letsencrypt
      - traefik.http.services.lunarr.loadbalancer.server.port=3000

  traefik:
    image: traefik:v3
    container_name: lunarr-traefik
    restart: unless-stopped
    command:
      - --providers.docker=true
      - --providers.docker.exposedbydefault=false
      - --entrypoints.web.address=:80
      - --entrypoints.websecure.address=:443
      - --certificatesresolvers.letsencrypt.acme.httpchallenge.entrypoint=web
      - --certificatesresolvers.letsencrypt.acme.email=you@example.com
      - --certificatesresolvers.letsencrypt.acme.storage=/letsencrypt/acme.json
      - --entrypoints.web.http.redirections.entrypoint.to=websecure
      - --entrypoints.web.http.redirections.entrypoint.scheme=https
    ports:
      - 80:80
      - 443:443
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - traefik-certs:/letsencrypt

volumes:
  lunarr-data:
  traefik-certs:
```

### Arch Linux (AUR)

Paquete comunitario que instala el binario y unidad systemd.

```bash
yay -S lunarr
sudo systemctl enable --now lunarr
```

### macOS (Homebrew)

Fórmula oficial para instalación y gestión como servicio.

```bash
brew install lunarr
brew services start lunarr
```

### Desarrollo local con Bun

Clonar el repositorio, instalar dependencias, copiar `.env.example` a `.env`, definir `AUTH_SECRET` y lanzar el servidor de desarrollo en puerto 5173.

```bash
bun install
cp .env.example .env
# Editar .env y establecer AUTH_SECRET
bun run dev
```

## ⚙️ Configuración

1. **Variables obligatorias**: Definir `AUTH_SECRET` (mínimo 32 caracteres aleatorios) y `ORIGIN` (URL pública exacta con esquema, host y puerto)
2. **Directorio de datos**: Configurar `LUNARR_DATA_DIR` (por defecto `/data` en Docker, `.lunarr` en desarrollo)
3. **Watchers para montajes de red**: Ajustar `LUNARR_WATCH_USE_POLLING`, `LUNARR_WATCH_INTERVAL_MS`, `LUNARR_WATCH_BINARY_INTERVAL_MS`, `LUNARR_WATCH_DEBOUNCE_MS`, `LUNARR_WATCH_WRITE_STABILITY_MS` si fallan eventos nativos
4. **Tokens de reproducción**: Modificar `LUNARR_SIGNED_PLAYBACK_TOKEN_TTL_SECONDS` (defecto 28800 = 8h) para Cast, AirPlay y clientes nativos
5. **Expiración claves API dispositivos**: Establecer `LUNARR_DEVICE_PAIRING_API_KEY_EXPIRES_IN_DAYS` (defecto 730, 0 = sin expiración)
6. **FFmpeg personalizado**: Definir `FFMPEG_PATH` si no está en PATH, y `FFMPEG_VAAPI_DEVICE` para transcodificación por hardware (defecto `/dev/dri/renderD128`)
7. **Bind de red**: Configurar `HOST` (defecto `0.0.0.0`) y `PORT` (defecto `3000`) en producción

## 🚀 Primeros pasos

1. Acceder a la interfaz web en `http://127.0.0.1:3000` (o al dominio configurado con Traefik)
2. Registrar el primer usuario: se convierte en administrador automáticamente
3. El registro posterior está deshabilitado por defecto hasta que un administrador lo active en Ajustes
4. Configurar bibliotecas en la consola de administración (locales, SFTP o WebDAV)
5. Añadir claves de API de TMDb en Ajustes para enriquecer metadatos
6. Instalar aplicaciones móviles/TV desde Google Play (Android, Android TV) o App Store (iOS, tvOS)
7. Emparejar dispositivos en la app para reproducción remota con Chromecast/AirPlay

## 💡 Casos de uso

- Servidor multimedia personal para películas y series en disco local, NAS o almacenamiento remoto SFTP/WebDAV
- Alternativa ligera a Plex/Jellyfin/Emby con foco en simplicidad y reproducción directa
- Streaming en red local e internet con transcodificación adaptativa y aceleración por hardware
- Gestión multiusuario con bibliotecas compartidas selectivamente y control parental básico vía roles
- Integración en stacks de autohospedado con Traefik, Authelia, etc., gracias a API documentada y healthcheck

## 🔒 Acceso remoto seguro

El compose incluido integra **Traefik v3** con resolución automática de certificados Let's Encrypt (ACME HTTP-01). Expone puertos 80/443, fuerza redirección HTTPS y valida el hostname vía label `Host(\`lunarr.example.com\`)`. Para mayor seguridad, combinar con Authelia/oauth2-proxy en la red Docker y restringir acceso a la UI de administración mediante middlewares de Traefik.

## 🛠️ Gestión y mantenimiento

### Verificaciones de integridad

Scripts incluidos para validar FFmpeg, node-av, runtime y transcodificación antes de desplegar o tras actualizaciones.

```bash
bun run check          # TypeScript + Svelte check
bun run build          # Build de producción
bun run test           # Suite de tests
bun run verify:ffmpeg
bun run verify:nodeav
bun run verify:runtime
bun run smoke:transcode
bun run smoke:hardware
```

### Comprobación de conectividad TMDb

Valida credenciales y obtención de metadatos/posters una vez configuradas las claves de API en la interfaz.

```bash
bun run verify:tmdb
```

### Healthcheck y monitorización

Endpoint de salud integrado para sondas de orquestadores (Kubernetes, Docker Swarm, Traefik). La consola de administración incluye monitor de trabajos, historial de escaneos y limpieza de caché de transcodificación.

### Recuperación de acceso admin

Documentado en `docs/troubleshooting.md`: restablecimiento de contraseña, desbloqueo de cuenta y reinicio de datos manteniendo la biblioteca.

## 📝 Licencia

MIT License - Ver archivo [LICENSE](LICENSE) para detalles.

---

> 📖 **Artículo original**: [Lunarr: Servidor de streaming multimedia autohospedado](https://genbyte.blogspot.com/2026/11/lunarr-servidor-de-streaming-multimedia.html)  
> 🎥 **Vídeo tutorial**: [Canal GENBYTE en YouTube](https://www.youtube.com/@GENBYTE)  
> 💬 **Comunidad**: [Telegram @LunarrApp](https://t.me/LunarrApp)