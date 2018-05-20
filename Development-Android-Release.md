This project uses Gradle 4.4 to build and release an APK file.  
To build the APK follow the steps, starting in the root directory of this project:

1. `cd android`

2. `gradlew assembleRelease --console plain`

3. `cd ..`

4. The generated APK-File needs to be signed. An unsigned APK-File can not be installed. To sign an APK you must create a keystore-File.  
Windows: `jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore postillon.keystore android\app\build\outputs\apk\release\app-release-unsigned.apk postillon`  
   Unix: `jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore postillon.keystore android/app/build/outputs/apk/release/app-release-unsigned.apk postillon`