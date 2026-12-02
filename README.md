# Holocron

Panel de administración y dashboard web para un servidor de medios casero.

Holocron es una aplicación web liviana, escrita en Go, para administrar de forma
remota el servidor de medios de la casa: hoy **Ginebra**, una notebook x86 con
Debian (empezó en una Raspberry Pi, y las releases siguen trayendo el binario
`arm64`). Ginebra corre **Jellyfin** como servidor de medios, **qBittorrent** para
descargas y las *arr (Radarr, Sonarr, Prowlarr, Bazarr) con Seerr para los pedidos. Se accede desde el navegador
dentro de la red local, no expone nada a internet, y reúne en un solo lugar el estado
del equipo y las tareas de mantenimiento habituales de la biblioteca.

Es **un solo binario**, sin dependencias en el destino: la interfaz (plantillas, CSS y
HTMX) va embebida en el ejecutable. Corre como servicio de systemd detrás de Caddy,
que es la portada de `merli.store`.

## Qué hace

- **Dashboard** — grilla de widgets con el estado del equipo (CPU, RAM, temperatura,
  uptime, load) y un resumen de cada herramienta.
- **Uso de disco** — espacio libre/ocupado por carpeta, con un explorador navegable
  que muestra el peso real de cada subcarpeta y archivo (tipo `du`, con drill-down).
- **Validador de nombres** — detecta las carpetas de Películas/Series que no cumplen
  la convención «Título (Año)», con lo esperado vs. lo encontrado.
- **Medios** — inventaría la biblioteca desde Jellyfin: título, año, identificadores
  externos (imdb/tmdb/tvdb) y si hay subtítulos en español. Los subtítulos los reporta
  Jellyfin, así que **no se recorre el disco** para averiguarlo y se detectan también
  los embebidos. La conexión se hace con **Quick Connect**: Holocron muestra un código,
  lo aprobás en Jellyfin y el token queda guardado, sin buscar API keys a mano.
- **Calidad de biblioteca** — el panel que dice qué está *mal*, no cuánto hay:
  ítems sin subtítulos en español, sin sinopsis, con título genérico (el scraper
  no los identificó), «fantasmas» que Jellyfin lista pero cuyo archivo ya no
  está, y episodios que se pisan con el mismo `SxxEyy`. Donde el arreglo es
  metadata, un botón le pide a Jellyfin que la vuelva a leer.
- **Subtítulos** — lista los medios sin subtítulo en español y permite buscarlos y
  descargarlos desde OpenSubtitles.
- **Ahora** — Actividad (qué se está mirando, qué llega, pedidos de Seerr, lo que
  buscan Radarr y Sonarr), Hardware (CPU, memoria, red, discos y la batería que hace
  de UPS) y Servicios (las units, las tareas programadas y el SMART), en vivo por SSE.
- **Stack** — las apps del servidor con su versión, su estado y sus dos entradas: por
  dominio y directo por IP.
- **Dispositivos** — los aparatos de la casa, cada uno con nombre de ciudad, foto de la
  ciudad y del aparato, IP y MAC, desde un `dispositivos.toml` que vive en el servidor.
- **Hollywood** — la configuración del launcher de la tele y la entrada a su página.
- **Gestión** — reiniciar o apagar servicios y el equipo, y el panel de
  actualizaciones del servidor.
- **En el teléfono** — se instala como app (PWA), con tema claro u oscuro.
- **Torrents** — administra qBittorrent (estado, progreso, velocidades, pausar/reanudar/
  borrar) y agrega descargas pegando un magnet-link, eligiendo entre las
  **categorías** que ya tenés configuradas en qBittorrent.

Los escaneos y trabajos pesados son **bajo demanda**: el usuario los dispara y los
resultados se cachean; nada corre en loop consumiendo el servidor de fondo.

## En el teléfono, como app

La web se instala en el iPhone como una app: en Safari, abrir
`https://holocron.merli.store`, **Compartir → Agregar a inicio**. Abre a pantalla
completa, con una barra de secciones abajo, «tirar para actualizar» y una página
propia cuando Ginebra no responde (fuera de casa con Tailscale apagado, o la
máquina apagada). Se actualiza sola con cada versión de Holocron. Detalle en
[`docs/features.md`](docs/features.md#feature-15--la-web-como-app-en-el-teléfono-pwa).

## App iOS

Además de la web hay una **app nativa en SwiftUI** ([`ios/`](ios/)) que cubre las
mismas áreas desde el teléfono: estado del servidor, torrents (pegar un magnet desde
el celular es el caso estrella), subtítulos y medios con explorador de disco. Con la
PWA quedó en segundo plano: no tiene las pantallas nuevas (Dispositivos, Hollywood,
algunas categorías de Calidad) y todavía no se decidió si se sigue manteniendo.

Habla con el servidor por una [API JSON versionada](docs/api.md) bajo `/api/v1`,
que es la **única parte autenticada**: la web sigue abierta dentro de la LAN, pero
un teléfono se va de la red. El token se genera en **Ajustes → App iOS**, se
muestra una sola vez y el servidor guarda sólo su digest.

Ver [`ios/README.md`](ios/README.md) para compilarla y configurarla.

## Instalación

En la Raspberry Pi (headless, por terminal). Descarga el último binario `arm64`
publicado, crea el usuario de servicio, instala la unit de systemd y arranca todo:

```sh
curl -fsSL https://github.com/criscardozo/holocron/releases/latest/download/install.sh | sudo bash
```

Cuando termina, imprime la URL de acceso (por defecto `http://<ip-de-la-pi>:8090`).
Abrila desde otra máquina de la LAN y configurá las carpetas de medios y las
credenciales de Jellyfin/OpenSubtitles/qBittorrent desde **Ajustes**.

> **El puerto por defecto es 8090**, no 8080: ese último suele estar tomado por la
> WebUI de qBittorrent en el mismo equipo. Si venías de una versión anterior,
> reinstalar cambia el puerto: actualizá el marcador del navegador y la dirección
> cargada en la app iOS. Para conservar el puerto viejo, instalá con
> `HOLOCRON_ADDR=:8080`.

Opciones (variables de entorno antes del `sudo bash`, o `sudo bash -s -- <flags>`):

```sh
# Instalar una versión puntual en lugar de la última
curl -fsSL …/install.sh | sudo HOLOCRON_VERSION=v0.1.0 bash

# Cambiar el puerto de escucha (default :8090)
curl -fsSL …/install.sh | sudo HOLOCRON_ADDR=:9000 bash

# Dar acceso de lectura/escritura a las carpetas de medios (hardening de systemd).
# Sin esto, el servicio no puede escribir subtítulos fuera de su estado.
curl -fsSL …/install.sh | sudo HOLOCRON_MEDIA_PATHS="/mnt/media /srv/downloads" bash
```

> El instalador baja el binario desde las
> [releases de GitHub](https://github.com/criscardozo/holocron/releases). Requiere que
> haya al menos una release publicada (ver [Publicar una release](#publicar-una-release)).

## Actualización

Desde **Ajustes → Actualizaciones**: Holocron se compara con la última release
publicada y, si hay una nueva, muestra los cambios y un botón para instalarla.

También podés volver a correr el instalador; es idempotente y **conserva** el puerto
y las carpetas de medios que ya tenías configuradas:

```sh
curl -fsSL https://github.com/criscardozo/holocron/releases/latest/download/install.sh | sudo bash
```

> **Cómo funciona el botón.** El servicio corre sin privilegios y con
> `ProtectSystem=strict`, así que **no puede** reemplazar su propio binario — a
> propósito. Lo que hace es dejar un archivo en su directorio de estado; una unit
> `holocron-update.path` (root) lo detecta y lanza un oneshot que corre el
> instalador, verifica el checksum y reinicia el servicio. El instalador arma todo
> eso solo; si no lo querés, instalá con `HOLOCRON_NO_UPDATER=1` y el panel te
> muestra el comando manual en vez del botón.
>
> **El botón pide el token de la API** (el mismo de la app iOS, que se genera en
> Ajustes). La web no tiene contraseña porque vive en una LAN de confianza, pero
> reiniciar el servicio es la única acción que no debería estar al alcance de
> cualquiera que pase por la red.

Para desinstalar (borra el binario, la unit y el usuario; **conserva** la base de datos
en `/var/lib/holocron`):

```sh
curl -fsSL …/install.sh | sudo bash -s -- --uninstall
```

## Configuración

Dos niveles:

- **Arranque** (flags o variables de entorno del servicio): `--addr` (default `:8090`),
  `--db` (default `/var/lib/holocron/holocron.db` bajo systemd), `--log-level`. Los
  flags pisan a las variables `HOLOCRON_ADDR` / `HOLOCRON_DB` / `HOLOCRON_LOG_LEVEL`.
- **Lo que da el servidor** (variables de entorno de la unit, todas opcionales; sin
  ellas, la pantalla correspondiente no aparece o se arma desde la UI):
  `HOLOCRON_WATCH_UNITS` y `HOLOCRON_WATCH_TIMERS` (Servicios),
  `HOLOCRON_SMART_FILE` (SMART), `HOLOCRON_UPDATES_FILE` (la tarjeta de
  actualizaciones de Gestión), `HOLOCRON_DISKS` (Disco), `HOLOCRON_MEDIA_FOLDERS`,
  `HOLOCRON_QUALITY_SKIP_SUBS` (bibliotecas que Calidad no revisa por subtítulos),
  `HOLOCRON_DEVICES_DIR` (Dispositivos: la carpeta con `dispositivos.toml` y sus fotos),
  `HOLOCRON_HOLLYWOOD_URL` (Hollywood: dónde contesta el launcher de la tele en la red de casa),
  `HOLOCRON_DIRECT_HOST` (Stack) y `HOLOCRON_MACHINE_NAME`. El detalle de cada una
  está en [`docs/features.md`](docs/features.md).
- **Aplicación** (desde la UI, persistido en SQLite): carpetas de medios, dirección de
  Jellyfin (el token se obtiene por Quick Connect), API key y usuario de OpenSubtitles,
  URL y credenciales de qBittorrent. Las credenciales viven en la base con permisos
  owner-only; nunca en el binario.

## Compilación (desde la MacBook)

Holocron **se compila en la máquina de desarrollo**; a la Pi solo va el binario. Todo
el toolchain (Go, `templ`) vive en la Mac.

```sh
make build       # binario para la Mac (chequeo rápido)
make build-pi    # cross-compila el binario arm64 para la Pi → dist/holocron-arm64
make check       # vet + lint + tests con -race + govulncheck
make run         # corre local en :8090
```

### Publicar una release

El instalador de la Pi baja el binario desde las releases de GitHub. Para publicar
una, **empujá un tag** con formato `vX.Y.Z`: el workflow de GitHub Actions
([`.github/workflows/release.yml`](.github/workflows/release.yml)) cross-compila el
binario `arm64`, genera su checksum SHA-256 y crea la release con ambos adjuntos.

```sh
git tag v0.1.0
git push origin v0.1.0
```

Como alternativa, para publicar desde la Mac sin depender de Actions (requiere el
[CLI `gh`](https://cli.github.com/) autenticado):

```sh
make release VERSION=v0.1.0
```

> Cada push y PR a `main` pasa además por el workflow de CI
> ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)): `vet`, tests con `-race`,
> `golangci-lint`, `govulncheck` y chequeos de `go mod tidy` y de plantillas al día.
> La app iOS no se compila en CI; se testea a mano con `make ios-test`.

### Deploy directo (sin release)

Si preferís empujar el binario a mano sin publicar una release:

```sh
make deploy PI=usuario@raspberrypi.local
```

## Documentación

- [Arquitectura y decisiones técnicas](docs/arquitectura.md) — stack, estructura,
  modelo de datos, seguridad, compilación y despliegue.
- [Especificación de features](docs/features.md) — detalle de cada pantalla.
- [Guía de UI](docs/ui.md) — tema «Noir»: tokens, componentes y las reglas a
  respetar al tocar la interfaz.
- [Roadmap por fases](docs/roadmap.md) — orden de construcción.

## Licencia

[MIT](LICENSE).
