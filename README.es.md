# NXKeeper

![GitHub Downloads](https://img.shields.io/github/downloads/davbuild/NXKeeper/total?style=for-the-badge)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/davbuild/?amount=1)

[English](README.md) · **Castellano**

Actualiza los archivos de la microSD de una Switch con copia de seguridad previa.
No necesita tener Python instalado: descarga el ejecutable desde
[Releases](https://github.com/davbuild/NXKeeper/releases).

Hay ejecutables para Windows y Linux (x86_64). Todavía no hay versión para macOS.

**Windows:** ejecuta `NXKeeper-windows-x64.exe`. No está firmado, así que SmartScreen puede avisar la primera vez.

**Linux** (x86_64, glibc 2.36 o posterior: Debian 12, Ubuntu 24.04, Fedora, Arch…):

```sh
tar -xzf NXKeeper-linux-x64.tar.gz
./NXKeeper
```

Los 7z se abren con `bsdtar`, que algunas distribuciones no traen instalado:

```sh
# Debian, Ubuntu, Mint
sudo apt install libarchive-tools
# Fedora
sudo dnf install bsdtar
# Arch
sudo pacman -S libarchive
```

En Linux la tarjeta tiene que estar montada (FAT32 o exFAT) y tu usuario debe poder escribir en ella.
Expúlsala antes de sacarla.

El programa guarda `backups/`, `cache/` y `ajustes.json` junto al ejecutable, así que ponlo en una
carpeta propia del PC. Si esa carpeta no se puede escribir, van a `%LOCALAPPDATA%\NXKeeper`
(Windows) o `~/.local/share/nxkeeper` (Linux).

La interfaz está en castellano y en inglés: elige el idioma en la lista de arriba a la derecha.
Empieza en castellano y recuerda tu elección.

La casilla «microSD» empieza vacía; después recuerda la última ruta que cargaste.

## Uso

1. **Analizar**: muestra la versión de Atmosphère, Hekate y el firmware máximo soportado.
2. **Actualizar**: lista todo el homebrew de la tarjeta. A los programas sin fuente puedes
   darles su repositorio con «Asignar repositorio…». «Buscar actualizaciones», marca lo que quieras y «Descargar y revisar».
   Verás cada archivo que va a cambiar antes de confirmar.
   Los programas que no llevan la versión dentro (payloads, módulos, trucos, scripts, iconos)
   se descargan al buscar y se comparan archivo a archivo: «al día» o «hay actualización».
   **Cambiar a la alternativa**: con Chiaki o PPSSPP seleccionado, instala Akira o el PPSSPP
   de naga y quita el antiguo. Los ajustes y partidas no se pasan al nuevo.
3. **Pack Nexus**: descarga la última publicación de la variante que elijas. Omite `sys-patch`
   y CyberFoil. Conserva tu `hekate_ipl.ini` y le añade la línea
   `kip1=` que el pack exige a las entradas CFW.
4. **ZIP o 7z propio**: aplica un ZIP o 7z que hayas descargado tú (p. ej. tu pack).
5. **Instalación limpia**: pack Nexus más los programas que marques. Lo antiguo se mueve a
   `_switchUpdater_old` en la tarjeta y se puede deshacer. No formatees nunca la tarjeta: una
   emuMMC en partición RAW se perdería y tampoco entra en las copias de archivos.
   También sirve con una tarjeta vacía o sin CFW: se marcan todos los programas. No crea la emuMMC.
6. **Copias de seguridad**: copia completa, restauración y borrado. Borrar la copia de una
   instalación limpia elimina también lo que apartó en la tarjeta.
7. **Tienda**: los programas de la [Homebrew App Store](https://hb-app.store/switch), con
   buscador y categorías. «Añadir tienda…» admite otras con el mismo formato (`repo.json`).
   Lo instalado queda anotado también para la App Store de la consola. No sustituye lo que ya
   se actualiza en «Actualizar».

Da igual que una descarga venga en ZIP o en 7z: se reconoce por el contenido y se
actualiza igual (el 7z se abre con libarchive: el `tar.exe` que trae Windows 10
y 11, o `bsdtar` en Linux).

## Siempre, en cualquier menú

Se ponen los hosts de bloqueo de Nintendo (`atmosphere\\hosts\\emummc.txt`, `sysmmc.txt` y
`default.txt`). Si ya tienes el archivo y bloquea, no se toca; si no bloquea, se le añaden las líneas.

## Trucos, scripts e iconos

- En «Pack Nexus» e «Instalación limpia» puedes dejar los trucos, ponerlos o quitarlos (reversible).
- Scripts `.te` de TegraScript y TegraExplorer, e iconos de Hekate (`nicholemattera/Hekate-Icons`):
  en «Actualizar» y como casillas de la instalación limpia. Tus imágenes no se sustituyen.
- `SystemWipe.te` y `SystemRestoreV3.te` borran o sustituyen la memoria de la consola si los ejecutas.

## Payloads

- `payload.bin`, `reboot_payload.bin`, `update.bin` (Hekate) y `fusee.bin` se actualizan con el
  pack Nexus (o con Atmosphère y Hekate si la tarjeta no usa un pack).
- TegraExplorer se actualiza desde su repositorio oficial, en la pestaña «Actualizar».
- Lockpick_RCM solo se detecta: su repositorio oficial está retirado y no se buscan copias.

## Temas y trucos

Aparecen en la pestaña «Actualizar».

- **Trucos:** base `HamletDuFromage/switch-cheats-db`. Añade los nuevos. Un archivo tuyo solo se
  sustituye si el de la base trae todos tus trucos (o si marcas «Sobrescribir también mis
  configuraciones»).
- **Temas:** los `.nxtheme` de `themes\\` con identificador de Themezer. Se envía ese identificador
  a themezer.net. «Posible actualización» se basa en la fecha; en la revisión verás si el archivo
  cambia. Actualizar el archivo no lo aplica: instálalo en la consola con NXThemes Installer.
- **Mods de juegos, `sys-patch` y parches de firmas** no se actualizan.

## Qué protege

- Antes de sustituir un archivo lo guarda en `backups\`. Restaurar deshace el cambio.
- Actualizar solo quita archivos si eliges quitar los trucos (quedan en la copia). Los módulos
  antiguos que ya no traiga un pack se quedan.
- Nunca escribe en `Nintendo`, `emuMMC`, `atmosphere\usb_content`, `usb_badges`, `hosts`
  ni en las rutas de `HATS-exclusions-used.json` o `config\aio-switch-updater\preserve.txt`.
- Conserva tus `.ini` salvo que marques «Sobrescribir también mis configuraciones».

## Límites

- Los marcados con ⓘ solo muestran la versión y un enlace («Abrir página»): no se descargan.
- No actualiza el firmware de la consola.
- No descarga parches de firmas (sigpatches / sys-patch) ni instaladores de contenido pirata.
- Con un pack modificado (Nexus) el sistema base está bloqueado para no mezclarlo con el oficial.
- La lista de programas se pide al arrancar a la API del catálogo (su dirección se puede cambiar con
  `NXKEEPER_CATALOG_URL`); si no responde, se usa la última copia o la lista incluida. No puede cambiar el repositorio ni las rutas de un programa incluido, ni Atmosphère, Fusee o Hekate.
- GitHub permite 60 consultas por hora sin cuenta; al agotarlas se leen sus páginas públicas.
- Las descargas se verifican con el SHA-256 que publica GitHub; si un archivo no lo tiene,
  solo se comprueba el tamaño.

## Licencia

[GNU General Public License v3.0](LICENSE).
