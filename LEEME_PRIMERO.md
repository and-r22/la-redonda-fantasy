# Fantasy LaLiga Manager — versión Flutter (Dart)

> **Novedad v0.16:** jugadores reales. El catálogo de `assets/datos/jugadores.json`
> es una foto de LaLiga Fantasy del 14-12-2026 con 578 jugadores activos (precio,
> puntos, media y últimas 5 jornadas reales). Los precios se dividen entre 10 al
> cargarlos (`escalaPrecios` en `lib/datos.dart`) para que la economía del juego
> siga funcionando: Raphinha cuesta 18,7 M€ en vez de 186,6. La plantilla inicial
> y el mercado salen de ese catálogo, y el mercado se renueva con otro jugador
> real cada vez que una puja se cierra. Para actualizar los datos, sustituye el
> JSON por una foto nueva con el mismo formato. Ojo: si ya tenías una partida
> guardada con los jugadores de ejemplo, usa «Restablecer demostración» en Perfil
> para empezar con los reales.

Un solo código para **Android, iOS y web** (y escritorio si lo activas).

> **Aviso importante:** este proyecto se escribió sin poder ejecutar Flutter (el entorno donde se creó no tiene el SDK).
> El código se revisó a mano, pero **no se ha compilado nunca**. Es normal que la primera vez salgan algunos errores
> pequeños: cópialos tal cual (el archivo y la línea que indica) y pídele a tu asistente que los corrija.

## 1. Preparar el ordenador (una sola vez)
1. Instala Flutter: https://docs.flutter.dev/get-started/install (elige tu sistema). Incluye Dart.
2. Abre una terminal y ejecuta `flutter doctor`; sigue lo que te pida (Android Studio para móvil Android, Xcode para iOS en Mac, Chrome para web).

## 2. Primera vez con este proyecto
En una terminal, dentro de esta carpeta:
```
flutter create --platforms=android,ios,web .
flutter pub get
```
(El primer comando añade las carpetas `android/`, `ios/` y `web/`; no toca tu código de `lib/`.)

## 3. Ejecutarla
- En el navegador: `flutter run -d chrome`
- En un móvil conectado o un emulador: `flutter run`
- Pruebas de puntos: `flutter test`

## 4. Sacar la app
- Web (para subir a Netlify, GitHub Pages…): `flutter build web` → carpeta `build/web`
- Android: `flutter build apk` → `build/app/outputs/flutter-apk/app-release.apk`
- iOS: necesita un Mac con Xcode: `flutter build ios`

## 5. Dónde editar (carpeta `lib/`)
| Quiero cambiar... | Archivo | Qué buscar |
|---|---|---|
| Colores de la app | `widgets.dart` | `cFondo`, `cPanel`, `cVerde`, `cAmarillo`… (arriba del todo) |
| Puntos por acción | `puntuacion.dart` | función `puntuar` |
| Dinero por punto, horas del mercado, tamaño de plantilla | `estado.dart` | `recompensaPorPunto`, `horasMercado`, `maxPlantilla` |
| Jugadores, plantilla inicial, calendario, equipos y colores | `datos.dart` | `mercadoInicial`, `plantillaInicial`, `calendario`, `clubs` |
| Pantallas y textos | `pantallas.dart` | busca el texto y cámbialo |
| Tarjeta de jugador, estadio, escudos | `widgets.dart` | `Tarjeta`, `Estadio`, `Escudo` |
| Lógica del mercado, ofertas, jornadas | `estado.dart` | clase `Estado` |
| Formaciones | `estado.dart` | lista `formaciones` (formato `4-4-2`) |
| Escudos y fotos oficiales | `assets/escudos/`, `assets/jugadores/` | PNG con el nombre de cada `LEEME.txt` |

Los precios están en **millones de euros** (`14.5` = 14.500.000 €). Al guardar con la app abierta en modo debug, pulsa `r` en la terminal (recarga rápida).

## 6. Qué incluye (equivale a la versión web/móvil en JavaScript)
Inicio (ligas + calendario) · Clasificación · Mi equipo (alineación con 7 formaciones y estadio con los colores del equipo favorito, plantilla, puntos por jornada) · Mercado (pujas anónimas de 24 h con cifra entera, ofertas por jugadores en venta, historial con beneficio/pérdida) · Perfil · herramientas de jornada (datos de ejemplo y cierre).
Los datos se guardan en el dispositivo; los demás managers están simulados.

## 7. Qué NO incluye todavía
- Introducir las estadísticas jugador a jugador y la importación en JSON (solo "Datos de ejemplo").
- Buscador y filtros por posición en el Mercado.
- Conexión a servidor (Supabase) para jugar con otras personas.
- Escudos y fotos oficiales (se usan los dibujados y la silueta hasta que añadas los PNG).
