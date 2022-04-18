Para crear paquetes de aplicaciones, consulte el documento oficial de Ionic:
* Configuración de Android: https://ionicframework.com/docs/developing/android

Establecer variables de entorno:
* export ANDROID_SDK_ROOT=/home/user/Android/Sdk/
* export PATH=${PATH}:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools

Aceptar licencias SDK:
* yes | /home/user/Android/Sdk/tools/bin/sdkmanager --licenses

Java8 en la ruta del sistema:
* export JAVA_HOME= /home/user/jvm/jdk1.8.0_231/
* export PATH=${PATH}:$JAVA_HOME

Instale Gradle y agréguelo a la ruta:
* export PATH=${PATH}:/home/user/gradle-6.7/bin

## Aplicación en desarrollo

```javascript
  ionic serve
```

## Generación de aplicaciones

* Cordova en modo "global":

  ```javascript
  npm i -g cordova
  ```
* Plataforma:

  ```javascript
  cordova platform add android --save
  ```
  
* Generar archivo: app-mapea-templates/platforms/android/app/build/outputs/apk/debug/app-debug.apk

  ```javascript
  ionic cordova build android
  ```
 