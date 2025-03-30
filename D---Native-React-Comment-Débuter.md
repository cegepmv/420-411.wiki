# D - Comment débuter en React Native

# 1 Créer votre projet avec le nom de votre choix.

    npx create-expo-app@latest manetteLab3 --template blank

# 2 Navigué dans le répertoire du projet

    cd manetteLab3

# 3 Créer le répertoire natifs

    npx expo prebuild

# 4 Exécutez les instructions pour que votre Cellulaire Android soit en developper mode

https://www.samsung.com/uk/support/mobile-devices/how-do-i-turn-on-the-developer-options-menu-on-my-samsung-galaxy-device/

# 5 Branchez maintenant votre cellulaire Android et mettez le en mode debug USB

Acceptez les autorisations lorsque la fenêtre aparait

    npx expo run:android

Le build devrait commencer et l'application devrait s'installer sur le cellulaire.

# 6 Partir expo

Plus souvent qu'autrement, il faut repartir expo et démarrer l'application directement du téléphone.

    npx expo start

# Référence

https://docs.expo.dev/tutorial/create-your-first-app/
