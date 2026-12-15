# Registro de personas en Android

Aplicación en Java para crear, consultar, actualizar y eliminar registros de personas. Guarda el nombre y el apellido en SQLite en el dispositivo. Una segunda pantalla muestra los registros en una tabla. El flujo funciona sin un servidor.

## Recorrido de ejemplo

| Acción | Qué se puede comprobar |
| --- | --- |
| Escribe Ana y Ruiz. Pulsa **Crear**. | El formulario muestra el ID que asignó SQLite. |
| Conserva el ID, borra el nombre en pantalla y pulsa **Consultar**. | Se recupera el registro de Ana Ruiz. |
| Cambia Ruiz por Mora y pulsa **Actualizar**. | La siguiente consulta devuelve Ana Mora con el mismo ID. |
| Pulsa **Listar** y luego **Regresar**. | La tabla muestra el ID, el nombre y el apellido. Se puede volver al formulario. |
| Pulsa **Eliminar** y consulta de nuevo el ID. | La aplicación indica que ese registro ya no existe. |

## Ejecutar en Android Studio

1. Abre la raíz del repositorio y sincroniza el proyecto con Gradle. Instala la plataforma del SDK 37 que utiliza [el módulo de la aplicación](app/build.gradle.kts).
2. Selecciona un emulador o dispositivo con Android 7.0 (API 24) o posterior.
3. Ejecuta el módulo `app`. El nombre de la aplicación instalada es **TestClase1**.

También puedes compilar con el wrapper del repositorio y ejecutar la prueba con un dispositivo conectado.

```bash
./gradlew :app:assembleDebug
./gradlew :app:connectedDebugAndroidTest
```

En Windows usa `gradlew.bat`. [PersonButtonsTest](app/src/androidTest/java/com/example/PersonButtonsTest.java) crea un registro temporal, prueba la consulta y la actualización, abre la tabla, regresa y elimina el registro.

## Código

- [MainActivity](app/src/main/java/com/example/MainActivity.java) valida las entradas y ejecuta las operaciones sobre SQLite.
- [Listado](app/src/main/java/com/example/Listado.java) lee los registros para la tabla.
- [conexiondb](app/src/main/java/com/example/conexiondb) contiene el esquema, la creación de la base local y la construcción de la tabla visual.
