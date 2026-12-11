# AstroPics Lab — downloads

AstroPics Lab is a desktop app for processing astrophotography, with local AI models: stacking, background extraction, star separation, denoise, colour calibration and more. Everything runs on your own computer.

**Website:** https://astropicslab.com · **Community:** https://community.astropicslab.com

This repository only hosts the release downloads. The "Source code" archives that GitHub adds to every release contain just this README, not the app.

## Download

Go to **[Releases → Latest](../../releases/latest)** and pick the file for your system:

| System | File | How to run it |
|---|---|---|
| Windows 10/11 (64-bit) | `AstroPicsLab_v…_b.zip` | Unzip it and run `AstroPicsLab.exe`. |
| Linux x86_64 | `AstroPicsLab-v…-x86_64.AppImage` | Make it executable, then double-click it (see below). |
| Linux x86_64 (alternative) | `AstroPicsLab-v…-linux-x86_64.tar.gz` | Unpack it and run `install.sh` (no sudo needed). |

**Linux** needs glibc 2.35 or newer: Ubuntu 22.04+, Linux Mint 21+, Debian 12, Fedora 36+. To make the AppImage executable:
- from a terminal: `chmod +x AstroPicsLab-v…-x86_64.AppImage`;
- or in the file manager: right-click → Properties → "Allow executing file as program".

To check a download, compare its SHA-256 with the one shown next to the file on the release page, for example with `sha256sum AstroPicsLab-v…-x86_64.AppImage` (Linux) or `Get-FileHash AstroPicsLab_v…_b.zip` (Windows PowerShell).

The release notes of each version are on its release page. The app tells you when a new version is out.

---

# AstroPics Lab — descargas

AstroPics Lab es una aplicación de escritorio para procesar astrofotografía, con modelos de IA locales: apilado, extracción de fondo, separación de estrellas, reducción de ruido, calibración de color y más. Todo funciona en tu propio ordenador.

**Web:** https://astropicslab.com · **Comunidad:** https://community.astropicslab.com

Este repositorio solo guarda las descargas de cada versión. Los archivos «Source code» que GitHub añade a cada release solo contienen este README, no la aplicación.

## Descarga

Entra en **[Releases → Latest](../../releases/latest)** y elige el archivo de tu sistema:

| Sistema | Archivo | Cómo ejecutarlo |
|---|---|---|
| Windows 10/11 (64 bits) | `AstroPicsLab_v…_b.zip` | Descomprímelo y ejecuta `AstroPicsLab.exe`. |
| Linux x86_64 | `AstroPicsLab-v…-x86_64.AppImage` | Dale permiso de ejecución y ábrelo con doble clic (ver abajo). |
| Linux x86_64 (alternativa) | `AstroPicsLab-v…-linux-x86_64.tar.gz` | Descomprímelo y ejecuta `install.sh` (no hace falta sudo). |

**Linux** necesita glibc 2.35 o superior: Ubuntu 22.04+, Linux Mint 21+, Debian 12, Fedora 36+. Para dar permiso de ejecución al AppImage:
- desde una terminal: `chmod +x AstroPicsLab-v…-x86_64.AppImage`;
- o en el gestor de archivos: botón derecho → Propiedades → «Permitir ejecutar el archivo como un programa».

Para comprobar una descarga, compara su SHA-256 con el que aparece junto al archivo en la página de la release; por ejemplo, con `sha256sum AstroPicsLab-v…-x86_64.AppImage` (Linux) o `Get-FileHash AstroPicsLab_v…_b.zip` (PowerShell en Windows).

Las notas de cada versión están en su página de release. La app te avisa cuando sale una versión nueva.
