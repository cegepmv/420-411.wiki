# D - Comment débuter en React Native

# 1 Créer votre projet avec le nom de votre choix.

    npx create-expo-app@latest manetteLab3 --template blank

# 2 Navigué dans le répertoire du projet

    cd manetteLab3

# 3 Mettre les variables d'environnements à jour

![](./img/androidHome.png)

    export ANDROID_HOME="/usr/lib/android-sdk"

Pour Windows, valider le path de votre installation du SDK dans Android Studio.

    set ANDROID_HOME=C:/Android/SDK

# 3.1 Installer les libs pour le build expo dev client (pas Expo Go)

    npx expo install expo-dev-client

    npx expo install expo-build-properties

    npm install -g eas-cli

# 3.2 Créer dans la racine de votre projet un fichier eas.json

    {
     "build": {
       "development": {
         "distribution": "internal",
         "android": {
           "buildType": "apk"
         },
         "ios": {
           "simulator": true
         }
       }
     }
    }

# 4 Créer les répertoires natifs

    npx expo prebuild

Les répertoire ios et android devraient être créés.

## 4.1 Créer un fichier ./android/local.properties

    sdk.dir=C:/Users/Utilisateur/AppData/Local/Android/Sdk
    cmake.dir=C:/Users/Utilisateur/AppData/Local/Android/Sdk/cmake/3.22.1

# 5 Exécutez les instructions pour que votre Cellulaire Android soit en developper mode

https://www.samsung.com/uk/support/mobile-devices/how-do-i-turn-on-the-developer-options-menu-on-my-samsung-galaxy-device/

# 6 Debug USB / Debug Wifi

Branchez maintenant votre cellulaire Android et mettez le en mode debug USB / Debug Wifi (à ON)

Notez bien l'adresse _ip_ et le _port_. Vous allez le réutiliser.

Sur le serveur distant, connectez-vous sur celui-ci avec la commande

    adb pair 10.10.x.x:port

Acceptez les autorisations lorsque la fenêtre aparait.

# 7 Valider la présence du téléphone

    adb devices

# 8 Exécutez pour Android

    npx expo run:android

Le build devrait commencer et l'application devrait s'installer sur le cellulaire. Vous verrez alors cet écran:

![](./img/expobuild.png)

# 8 Partir expo

Plus souvent qu'autrement, il faut repartir expo et démarrer l'application directement du téléphone.

Assurez-vous d'être en mode **development build**.

![](./img/expobuild2A.png)

    npx expo start

# 9 Troubleshooting

## Ajout du keystore file debug.keystore

Si vous avez cette erreur lors de commande : npx expo run:android

Erreur: Task :app:validateSigningDebug FAILED

Aller dans ./android/app

    keytool -genkey -v -keystore debug.key

# Référence

https://docs.expo.dev/tutorial/create-your-first-app/
