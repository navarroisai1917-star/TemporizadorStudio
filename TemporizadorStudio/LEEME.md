# Temporizador Studio para Android

Proyecto Android (WebView a pantalla completa, en horizontal) con el estudio dentro.

## Opción A: sin instalar nada (GitHub)
1. Crea un repositorio nuevo en github.com (puede ser privado).
2. Sube TODO el contenido de esta carpeta (incluida la carpeta oculta `.github`).
   Desde el navegador: "Add file" → "Upload files" y arrastra los archivos y carpetas.
3. Entra a la pestaña **Actions**. La compilación "Compilar APK" empieza sola (tarda unos 3 a 5 minutos).
4. Al terminar, abre la ejecución y descarga **TemporizadorStudio-apk** (viene en un .zip con el .apk dentro).
5. Pasa el .apk a tu teléfono, ábrelo y permite "instalar apps de origen desconocido".

## Opción B: Android Studio
1. Abre esta carpeta con Android Studio (File → Open).
2. Espera a que sincronice y usa Build → Build APK(s).

## Notas
- Necesita internet: las fuentes y la librería que arma el MP4 se cargan de internet.
- Los videos se guardan en Descargas/Temporizador Studio.
- Para actualizar el estudio, reemplaza `app/src/main/assets/index.html` y vuelve a compilar
  (sube `versionCode` en `app/build.gradle` para instalarlo encima del anterior).
- El APK va firmado con una clave de depuración: sirve para instalarlo tú mismo, no para Google Play.
