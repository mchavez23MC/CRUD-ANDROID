# Registro de personas en Android

**Materia:** Lenguajes de Programación · **Período:** 2026-2 · **Estado:** práctica con CRUD local implementado.

Aplicación Android para crear, consultar, actualizar y eliminar registros de personas. Guarda ID, nombre y apellido en una base SQLite local.

## Capturas / Demo

La prueba [PersonButtonsTest](app/src/androidTest/java/com/example/PersonButtonsTest.java) reproduce el flujo de los botones en un dispositivo. Para una demo manual: guarda una persona ficticia, busca por el ID generado, cambia el apellido, abre el listado y elimina el registro. Falta una captura real en `docs/screenshots/`.

## Funcionalidad

- Crear registros y mostrar el ID generado.
- Consultar, modificar y eliminar por ID. Las consultas usan parámetros en lugar de concatenar valores.
- Listar registros en una segunda pantalla y volver al formulario.
- Hito: [versión del taller del 12 de noviembre](https://github.com/mchavez23MC/CRUD-ANDROID/commit/31858a8e).

## Tecnologías

Android Studio, Java, SQLite con `SQLiteOpenHelper`, vistas XML, Gradle y pruebas instrumentadas de AndroidX. El archivo de construcción fija `compileSdk` y `targetSdk` en 37, `minSdk` en 24 y compatibilidad del código Java en 11.

## Ejecución

1. Clona `git clone https://github.com/mchavez23MC/CRUD-ANDROID.git` y abre la raíz en Android Studio.
2. Sincroniza Gradle con Android SDK 37 instalado. Selecciona un emulador o un dispositivo compatible y ejecuta `app`.
3. Con el emulador o dispositivo conectado, ejecuta la prueba con `./gradlew connectedDebugAndroidTest` (en Windows, `gradlew.bat connectedDebugAndroidTest`).

## Métricas de progreso

| Indicador | Valor al 14 de diciembre de 2026 |
| --- | --- |
| Commits en main, antes de este README | 6 |
| Última actualización de main | 2026-11-12 |
| Evidencia de pruebas | Prueba instrumentada de flujo CRUD; cobertura no medida |

## Reflexión y aprendizajes

La clave del registro generado por SQLite permite que el formulario y el listado operen sobre la misma fila. Separar la definición de la tabla, el acceso a la base y la interfaz facilita identificar dónde falla una operación. Una mejora concreta sería separar el acceso a datos de la actividad y añadir pruebas para IDs inexistentes y entradas incompletas.
