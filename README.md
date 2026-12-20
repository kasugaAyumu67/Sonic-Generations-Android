# Sonic Generations (Android)

Port Android de *Sonic Generations* (Xbox 360, 2011) sobre ReXGlue, compilado por GitHub Actions para arm64.

**No incluye contenido del juego.** Necesitas tu propia copia (`default.xex` del disco de Xbox 360).

## Build

El workflow `.github/workflows/android.yml` descarga el disco desde el secreto de repositorio `SG_DATA_URL`
(enlace directo a un `.zip` con el disco extraído, con `default.xex` dentro) y genera el APK debug.

## Estado

- Esqueleto Android (Gradle, NDK 27.2, minSdk 30, arm64) copiado de la referencia rex32054-web/SonicGenerations-android.
- Pendiente: controles táctiles Android (el backend de `ios/rexglue-sdk/src/input/touch/` es solo iOS),
  layouts clásico y moderno, ultrawide sin estirar y pruebas en GPU Mali.
