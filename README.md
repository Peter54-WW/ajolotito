Ajolotito Hambriento

Mascota virtual para Android: un ajolote al que le da hambre con el paso del tiempo. Cuando tiene hambre, la app te avisa con una notificación en el teléfono.

La app no manda avisos entre las 10 de la noche y las 8 de la mañana, tiene un límite de avisos al día y solo pide permiso de notificaciones cuando tú decides activarlas.


APK

Lista para instalar: apk/Ajolotito.apk (16.9 MB)

Salida de Flutter: build/app/outputs/flutter-apk/app-release.apk

Para compilarla:

flutter build apk --release --target-platform android-arm64

El APK funciona en teléfonos arm64 (casi todos los Android recientes). Para instalarlo, copia el archivo .apk al teléfono, ábrelo y permite instalar apps de origen desconocido.

La app solo pide permiso de notificaciones (Android 13 o más nuevo), y lo hace cuando tocas "Avísame cuando tenga hambre". Para ver los avisos en pocos minutos, activa el Modo clase (1 hora equivale a 1 minuto) y minimiza la app.


Estructura del código

Todo el código está en la carpeta lib:

dominio: las reglas de la mascota (hambre, humor, horarios de silencio, permisos y qué avisos programar).

infra: la conexión con las notificaciones del teléfono y el almacenamiento de datos.

presentacion: el dibujo del ajolote y las pantallas de la app (principal y ajustes).

app.dart y main.dart: el arranque de la app.

La carpeta test tiene las pruebas de la app.


Capturas de la app

Tomadas en un teléfono con el APK instalado.

Ajolote feliz

![](capturas/app_01_feliz.png)

Explicación antes del permiso

![](capturas/app_02_pre_permiso.png)

Avisos programados

![](capturas/app_03_avisos.png)

Notificación de hambre

![](capturas/app_04_notificacion.png)

Ajustes por categoría

![](capturas/app_05_ajustes.png)

Aviso de que está lleno

![](capturas/app_06_lleno.png)


Evidencia del ciclo TDD

Rojo: las pruebas se escriben primero y fallan. Al correr flutter test con lib/ todavía vacía, nada compila.

![](capturas/error_01_rojo_no_compila.png)


Pruebas de escritorio

Se corrieron en Visual Studio Code con el comando flutter test. Cada captura muestra el archivo de prueba abierto y, en la terminal, el nombre de cada prueba y el resultado. En total son 74 pruebas y todas pasan.

1. mascota_test.dart (16 pruebas): la saciedad baja 10 puntos por hora y nunca baja de 0, y el humor del ajolote cambia según la saciedad.

![](capturas/01_mascota_test.png)

2. pantalla_test.dart (3 pruebas): la pantalla muestra al ajolote feliz y el botón de avisos, dar de comer sube la saciedad y el permiso solo se pide después de explicar y aceptar en el diálogo.

![](capturas/02_pantalla_test.png)

3. permiso_test.dart (6 pruebas): el permiso de notificaciones al inicio, al aceptarlo, al rechazarlo (no se insiste y se guía a Ajustes) y al activarlo después desde Ajustes.

![](capturas/03_permiso_test.png)

4. planificador_test.dart (13 pruebas): qué avisos se programan en un día normal y que ninguno caiga en horas de silencio (los que caen ahí se pasan a las 8:00).

![](capturas/04_planificador_test.png)

5. politica_payload_test.dart (12 pruebas): las horas de silencio de 22:00 a 8:00 (cruzando la medianoche) y lo que lleva cada notificación.

![](capturas/05_politica_payload_test.png)

6. servicio_test.dart (14 pruebas): guardar y recuperar al ajolote, programar los avisos sin duplicarlos, no programar nada sin permiso y reemplazar el aviso viejo al dar de comer.

![](capturas/06_servicio_test.png)

7. vm_test.dart (10 pruebas): la lógica de la pantalla: no pedir permiso al abrir, activar avisos, dar de comer con la panza llena o con hambre, y los toques en las notificaciones.

![](capturas/07_vm_test.png)

8. Todas las pruebas juntas (flutter test): 74 pruebas, todas pasan.

![](capturas/08_todas_las_pruebas.png)


Pruebas rápidas en la app

1. Primera vez: abre la app. No debe aparecer ningún mensaje pidiendo permiso.

2. Antes del permiso: toca "Avísame cuando tenga hambre" y luego "Ahora no". No debe salir el mensaje del sistema.

3. Permiso: toca "Avísame cuando tenga hambre" y luego "Sí, avísame". Sale el mensaje de Android y, al aceptar, aparece la lista de avisos.

4. Prueba inmediata: toca "Probar una notificación ahora". La notificación debe llegar al momento.

5. Modo clase: actívalo y minimiza la app. El aviso de hambre llega a los 6 minutos y el de hambre fuerte a los 8.5.

6. Botón en la notificación: toca "Dar de comer" en la notificación. Se abre la app y el ajolote come.

7. Lleno: toca "Dar de comer" cuando el ajolote acaba de comer. Debe salir "Xólotl está llenísimo; ni un acocil más."


Cómo correr el proyecto

flutter pub get

flutter run

Para correr las pruebas de escritorio:

flutter test
