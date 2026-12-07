# Habla Fluido: aprende inglés con un tutor de IA

Pronunciación, oído, lectura, escritura y conversación con repetición espaciada y un tutor de IA.

**Autor:** Jonathan Venancio Aguilar Hernandez  
**Materia:** Desarrollo Móvil Integral · UTNG  
**Basado en:** Manual paso a paso con TDD del Prof. Anastacio Rodríguez García

## Descripción

Para esta actividad armé "Habla Fluido", una app para practicar inglés que junta un plan diario (reparte el tiempo entre oído, pronunciación, lectura, escritura y conversación), ejercicios con retroalimentación inmediata, repetición espaciada con SM-2 y un tutor conversacional de IA.

La IA no se llama directo desde la app: pasa por un proxy en Node (`proxy/`) que guarda la llave, arma el prompt del lado del servidor, valida entradas y salidas y limita el uso. La app trae un tutor simulado y una voz simulada, por eso se puede probar sin internet ni costo. La voz real usa `flutter_tts` y `speech_to_text`.

## Estructura del proyecto

```text
habla_fluido/
  (raíz)
    pubspec.yaml
  lib/
    dependencias.dart  main.dart
  lib/datos/
    almacen_avance.dart  tutor_http.dart  tutor_simulado.dart  voz_real.dart  voz_simulada.dart
  lib/dominio/
    almacen.dart  comparador.dart  excepciones.dart  frase.dart  lectura.dart  nivel.dart  plan_diario.dart  progreso.dart  reglas.dart  repaso.dart  tutor.dart  voz.dart
  lib/presentacion/pantallas/
    pantalla_conversacion.dart  pantalla_dictado.dart  pantalla_escritura.dart  pantalla_inicio.dart  pantalla_lectura.dart  pantalla_pronunciacion.dart  pantalla_repaso.dart  widgets.dart
  lib/presentacion/vm/
    aprendizaje_vm.dart  conversacion_vm.dart  dictado_vm.dart  escritura_vm.dart  lectura_vm.dart  pronunciacion_vm.dart  repaso_vm.dart
  proxy/
    prompt.js  server.js
  proxy/test/
    proxy.test.js
  test/
    comparador_test.dart  repaso_progreso_test.dart  tutor_test.dart  vms_test.dart
```

## Cómo correrlo

Todo esto se corre desde la terminal de Visual Studio Code, parado en la carpeta de la app. El repo trae solo el código (`lib/`, `test/` y `pubspec.yaml`), por eso el primer paso es generar la plataforma Android:

```bash
flutter create .
flutter pub get
flutter test
flutter run                                   # tutor simulado
flutter run --dart-define=TUTOR_URL=https://tu-servidor.com/tutor
```

`flutter create .` no pisa el código de `lib/`; solo agrega las carpetas `android/`, `ios/` y las demás que faltan. Si `flutter pub get` se queja de alguna versión, borra esa línea del `pubspec.yaml` y mete el paquete con `flutter pub add`, que siempre elige una versión compatible.

### Configuración de Android

En `android/app/src/main/AndroidManifest.xml`, dentro de `<manifest>`:

```xml
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
<uses-permission android:name="android.permission.INTERNET"/>
```

En Android 11 o superior se agrega un bloque `<queries>` con `<intent><action android:name="android.speech.RecognitionService"/></intent>` y otro con `android.intent.action.TTS_SERVICE`, para que la app vea los servicios de voz del teléfono. Revisa el README vigente del paquete `speech_to_text`.

El reconocimiento de voz lo hace el servicio del sistema (Google en Android) y el audio puede viajar a sus servidores, así que hay que decirlo en el aviso de privacidad.

## Proxy del tutor (Node)

Para usar el tutor de IA real primero corres el proxy. Todo esto desde la carpeta `proxy/`:

```bash
cd proxy
node --test
export ANTHROPIC_API_KEY=tu_llave
node server.js
```

En el emulador de Android el "localhost" de tu computadora es `10.0.2.2`, así que la app se corre con `--dart-define=TUTOR_URL=http://10.0.2.2:8787/tutor`. Los valores de `--dart-define` quedan dentro de la app compilada, por eso sirven para la URL y nunca para secretos reales.

## Generar el APK para el teléfono

Ya con la configuración de Android lista, desde la misma carpeta:

```bash
flutter build apk
```

El archivo queda en `build\app\outputs\flutter-apk\app-release.apk`. Lo pasas al teléfono (cable USB, Drive o como prefieras), lo abres y aceptas instalar apps de origen desconocido. Igual, con el teléfono conectado y la depuración USB activa, puedes correrla directo con `flutter run`.

## Capturas de la app funcionando

Capturas tomadas en el celular con la app corriendo:

<img src="capturas/app/app_1.jpg" alt="Ejercicio de dictado" width="240">
<img src="capturas/app/app_2.jpg" alt="Plan del día" width="240">

## Nota

El código está tal cual viene en el manual. Lo único que cambié fue la sangría, que venía con espacios especiales del Word y rompe el YAML y Dart.
