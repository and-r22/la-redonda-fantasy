# Compilar el APK desde la tablet (sin PC)

La compilación la hace GitHub gratis en la nube. Tú solo subes el proyecto
y descargas el APK. Rowan te guía paso a paso en el chat; esto es el resumen.

## 1. Cuenta y repositorio
1. Entra en github.com y crea una cuenta si no tienes.
2. Crea un repositorio nuevo, **privado**, llamado por ejemplo `fantasy-laliga`.
   No marques ninguna casilla de README ni .gitignore: tiene que nacer vacío.

## 2. Subir el proyecto
1. Descomprime el ZIP en la tablet.
2. En el repositorio: **Add file → Upload files**.
3. Sube **el contenido** de la carpeta del proyecto (no la carpeta entera):
   `pubspec.yaml`, `lib/`, `assets/`, `test/`, `supabase/` y los demás archivos.
   La estructura de carpetas tiene que conservarse tal cual.
4. Abajo, pulsa **Commit changes**.

## 3. El archivo que compila
El ZIP ya trae `.github/workflows/build-apk.yml`, pero al subir desde la
tablet esa carpeta oculta a veces no sube. Si no la ves en el repositorio:

1. **Add file → Create new file**.
2. En el nombre escribe exactamente: `.github/workflows/build-apk.yml`
   (GitHub crea las carpetas al escribir las barras).
3. Pega el contenido de `build-apk.yml` que te pasa Rowan y pulsa
   **Commit changes**.

## 4. Compilar y descargar
1. Pestaña **Actions** del repositorio → **Compilar APK** → **Run workflow**.
2. Espera unos minutos a que salga el tic verde.
3. Entra en esa ejecución y, abajo, en **Artifacts**, descarga
   `fantasy-laliga-apk`. Dentro va `app-release.apk`.
4. Pásate el APK al móvil e instálalo. Android pedirá permitir instalar
   apps de esa fuente: es normal, es tu propia app sin firmar para la tienda.

## Si sale una X roja
No pasa nada: es la primera vez que este código se compila. Abre la
ejecución, copia el error (archivo y línea) y pásaselo a Rowan, que te lo
corrige y te devuelve el archivo arreglado para subirlo igual que en el paso 2.
