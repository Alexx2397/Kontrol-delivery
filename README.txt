KONTROL - prototipo Android

Contenido:
- www/index.html: prototipo web funcional para probar en navegador.
- android/: proyecto Android Studio (Java + WebView) que empaqueta la misma interfaz en una app.

Funciones implementadas:
- Ingresos y gastos en USD o VES.
- Plataformas: Armi, Clientes particulares, Pedidos propios / particulares, Otra plataforma.
- Categorías de gastos: Gasolina, Comida, Mantenimiento, Otros, Repuestos.
- Fecha, nota, propina y kilómetros.
- Resumen hoy/semana/mes/historial.
- Tasa USD/VES obtenida de BCV Today API, que documenta que recopila la publicación pública del BCV: https://bcv.today/api/
- Almacenamiento local del navegador/WebView, exportación CSV y copia de respaldo JSON.

Para generar APK:
1. Abrir la carpeta android/ con Android Studio.
2. Esperar la sincronización de Gradle.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. El APK de depuración quedará en app/build/outputs/apk/debug/app-debug.apk.

Importante:
- Este entorno no incluye Android SDK ni Gradle, por lo que no se ha compilado ni probado un APK.
- La tasa requiere internet; si no hay conexión, se muestra la última tasa guardada.
- Los datos son locales y se pierden si se borran los datos de la app o se desinstala; exporta respaldos periódicamente.

Compilación automática en GitHub:
- El proyecto incluye .github/workflows/android-apk.yml.
- Sube la carpeta kontrol a un repositorio GitHub y ejecuta la acción "Build Kontrol APK" desde Actions.
- Al terminar, descarga el artefacto "Kontrol-APK" que contiene app-debug.apk.
