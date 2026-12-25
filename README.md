# Kozue

Lector de feeds (RSS, Atom, JSON Feed) para Windows · [kozue.app](https://kozue.app/). Funciona sin servidor, guardando todo en tu PC, o con Miniflux y otros servicios RSS.

*A feed reader (RSS, Atom, JSON Feed) for Windows, in 13 languages. It works without a server, keeping everything on your PC, or with Miniflux, FreshRSS and other RSS services. [Download and help in English](https://kozue.app/en/).*

## Descargar

En la [Microsoft Store](https://apps.microsoft.com/detail/9N1N12TKRVL7?cid=kozue-github) (gratis, firmada y con actualizaciones automáticas) o desde la terminal: `winget install 9N1N12TKRVL7 --source msstore`.

O en [Releases](https://github.com/kozue-app/kozue/releases), la última versión:

- `Kozue-Setup-X.Y.Z.exe`: instalador (solo para tu usuario, sin permisos de administrador, o para todos). Desde la 0.40.0 se actualiza solo (se puede desactivar en Ajustes → Datos).
- `Kozue-X.Y.Z-portable.exe`: versión portátil, sin instalar. Avisa cuando hay versión nueva.
- `Kozue-X.Y.Z-sbom.cdx.json`: lista de componentes (SBOM, CycloneDX).
- `latest.yml` y `Kozue-Setup-X.Y.Z.exe.blockmap`: los usa el instalador para actualizarse.

Los instaladores de Releases aún no están firmados (la versión de la Store sí): Windows SmartScreen puede avisar la primera vez («Más información» → «Ejecutar de todas formas»).

## Beta, comentarios y errores

Kozue está en beta hasta la 1.0. Si lo usas a diario, tu opinión ayuda mucho: [guía para probar Kozue](https://kozue.app/es/beta.html) · [beta guide](https://kozue.app/en/beta.html).

- **Ideas, preguntas y comentarios:** en [Discussions](https://github.com/kozue-app/kozue/discussions).
- **Errores:** en Kozue, Ajustes → Diagnóstico → Errores → «Enviar a GitHub…» (prepara el informe sin tus direcciones ni contraseñas), o abre un [issue](https://github.com/kozue-app/kozue/issues/new/choose).
- **Sin cuenta de GitHub:** escribe a hello@kozue.app.

Se puede escribir en español o en inglés. Este repositorio solo publica las versiones; el código fuente no es público.

## Privacidad

Kozue no tiene servidores propios ni recoge datos de uso: [política de privacidad](PRIVACY.es.md) · [privacy policy](PRIVACY.md).

## Licencia

Kozue es gratis y de código cerrado: [licencia de uso](EULA.es.md) · [license agreement](EULA.md). Las licencias de los componentes de terceros van junto a Kozue.exe (THIRD_PARTY_NOTICES.txt).
