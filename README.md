# Repositorio de compilación automática de APK

Este repositorio **no necesita código fuente suelto**. Solo sube un `.zip` con tu
proyecto Android (Gradle) y GitHub Actions hace el resto:

1. Detecta el ZIP nuevo o actualizado.
2. Lo extrae y localiza el proyecto (con o sin carpeta contenedora).
3. Detecta versión de AGP/Gradle y `compileSdk`, e instala lo necesario.
4. Compila `assembleDebug` firmado con `.ci/debug.keystore` (firma estable).
5. Publica el APK en **Releases** (descarga directa desde el teléfono) y como artefacto.

## Uso

- **App nueva:** sube `MiApp.zip` (Add file → Upload files, o `git push`).
- **Nueva versión de la misma app:** sube el ZIP con el **mismo nombre**; reemplaza al anterior y se recompila.
- **Varias apps:** cada ZIP con nombre distinto se compila por separado.
- **Recompilar a mano:** Actions → *Build APK desde ZIP* → Run workflow (ruta del ZIP, o vacío para todos).

## Requisitos únicos (una sola vez)

- Settings → Actions → General → Workflow permissions → **Read and write permissions**.
- El ZIP debe contener un proyecto con `settings.gradle` o `settings.gradle.kts`.
- Subida por navegador: máx. 25 MB por archivo; con `git push`, hasta 100 MB.

## Notas

- Si el proyecto trae `gradlew` + `gradle-wrapper.jar` se usa; si no, se elige la versión de Gradle según su AGP.
- Si el proyecto define su propia firma, esa se respeta; si no, se usa `.ci/debug.keystore`.
- Compila solo código de tu confianza: un build ejecuta lo que traiga el ZIP.
