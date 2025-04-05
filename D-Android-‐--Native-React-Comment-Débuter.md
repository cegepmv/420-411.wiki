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

# 4 Créer les répertoires natifs

    npx expo prebuild

Les répertoire ios et android devraient être créés.

## 4.1 Ajout Debug keystore

Aller dans ./android/app

    keytool -genkey -v -keystore debug.keystore -storepass android -alias androiddebugkey -keypass android -keyalg RSA -keysize 2048 -validity 10000

## 4.2 Mettre exécutable gradlew

N'oubliez pas de mettre gradlew sous .\android en exécutable via la commande chmod.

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




# Référence

https://docs.expo.dev/tutorial/create-your-first-app/
