# Repo90 — paquete de actualización de identidad

## Incluye
- Logotipo Repo90 en PNG.
- Iconos PWA 192, 512 y 1024 px.
- `index.html` y `manifest.webmanifest` actualizados con el nombre Repo90.
- `app-branding-patch.js`: bundle web extraído del APK con el rótulo principal corregido.
- `repo90-brand.css`: capa de estilos para encabezado y paleta negro / lima.
- Mockup visual de la nueva aplicación.

## Auditoría del archivo recibido
El ZIP original contiene únicamente `recomposicion-90-debug.apk` y `recomposicion-90-release-unsigned.aab`; no incluye el proyecto fuente Android/Capacitor ni los archivos editables de React. Este paquete prepara la actualización de la capa web/PWA, pero no permite reconstruir de forma segura el APK nativo ni cambiar su icono de launcher y splash nativo sin el proyecto fuente.

## Referentes funcionales revisados
- Smart Fit: cuestionario de objetivos, plan personalizado, videos e información de ejercicios, registro de cargas y notas de sesión.
- Bodytech: entrenamiento adaptado a objetivos, condición, tiempo disponible, lugar, frecuencia y equipo; sesiones diarias, progreso y entrenamiento en casa.

## Recomendación funcional para Repo90
El bundle actual ya contempla Rutina, Progreso, Alimentación y Perfil, además de prueba gratuita y planes. La siguiente evolución recomendada es:
1. Ficha de ejercicio con video/ilustración, músculos, técnica, series, repeticiones, descanso y sustituciones.
2. Registro de cargas, repeticiones reales, esfuerzo percibido y notas por sesión.
3. Plan adaptativo según objetivo, nivel, días, tiempo, lugar y equipo.
4. Historial con gráficas de peso, cintura, fuerza, adherencia y rachas.
5. Biblioteca de sesiones para casa y gimnasio.
6. Mantener el acceso demo/administrador ilimitado separado de cualquier flujo de pago, y la selección de plan al terminar los 7 días de prueba.

No se ha modificado ni simulado un sistema de pagos ni se han inventado credenciales administrativas.

## Integración
Copia el contenido de `public/` sobre la carpeta web pública de tu proyecto Capacitor/PWA, conservando la ruta `assets/` y `icons/`. Los nombres de los bundles se mantienen para que `index.html` los encuentre sin cambios. Para que el icono de Android instalado y la pantalla splash nativa cambien también, hace falta regenerar el proyecto Android desde el código fuente y configurar los recursos nativos de launcher/splash.
