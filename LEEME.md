# RNE Arquitectura · proyecto Android

App de consulta de las normas A.010 a A.140 del Reglamento Nacional de Edificaciones.
Funciona sin internet (solo las tipografías se descargan si hay conexión).

## Opción A · Obtener el APK sin instalar nada (GitHub, gratis)

1. Crea una cuenta en https://github.com (si no tienes).
2. Pulsa **New repository**, ponle un nombre (por ejemplo `rne-arquitectura`) y créalo.
3. En el repositorio vacío pulsa **uploading an existing file** y arrastra **todo el contenido**
   de esta carpeta (incluida la carpeta oculta `.github`). Pulsa **Commit changes**.
   - Si tu explorador no muestra `.github`, sube igual el resto y luego crea el archivo
     `.github/workflows/construir-apk.yml` con **Add file → Create new file**, pegando su contenido.
4. Ve a la pestaña **Actions**. Verás "Construir APK" en marcha (tarda 3 a 5 minutos).
5. Cuando tenga el check verde, entra a esa ejecución y descarga **RNE-Arquitectura-APK**
   (es un .zip con el archivo `app-debug.apk`).
6. Pasa el APK al celular, ábrelo y acepta **instalar apps de origen desconocido**.

## Opción B · Con Android Studio

1. Abre Android Studio → **Open** → elige esta carpeta.
2. Espera a que sincronice Gradle.
3. Menú **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
4. El APK queda en `app/build/outputs/apk/debug/app-debug.apk`.

## Actualizar el contenido

El contenido de la app es un solo archivo: `app/src/main/assets/index.html`.
Reemplázalo por una versión nueva y vuelve a compilar.

## Para publicarla en Google Play

Hace falta un APK/AAB firmado con tu propia clave (Build → Generate Signed Bundle / APK
en Android Studio) y una cuenta de desarrollador de Google Play. `icono-512.png` sirve como ícono de la tienda.
