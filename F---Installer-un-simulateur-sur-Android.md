# Similateur sous Android

1. Rendez-vous dans Android Studio et cliquez sur le petit icône suivant:
   ![](./img/androiddevicemanager.png)

2. Cliquez sur le + en haut. Prenez l'option _create virtual device_.
   ![](./img/ajoutdevice.png)

3. Choisissez une cellulaire dans la liste avec une version de API.
   ![](./img/listeDevice.png)

4. Choisissez les options (version du API, etc.)

5. Validez que le celullaire est dans la liste des devices.
   ![](./img/validationdevice.png)

6. Maintenant, quand vous aurez à faire un test. Vous allez pouvoir sélectionner ce nouveau téléphone.
   ![](./img/executerAvecSimulateur.png)

# Connectez votre téléphone avec Wifi (simulateur)

Toujours à l'aide de Android Studio, dans **Device Manager**.

1. Cliquez sur le bouton Play de votre téléphone virtuel.

![](./img/startSim.png)

Le cellulaire devrait être dans votre écran après son démarrage.

![](./img/simExemple.png)

2. Ouvrez un terminal et entrez la commande :
   adb devices

Vous devriez voir au moins un emulateur connecté.

![](./img/emulateurConnecte.png)

3. Rendre votre cell en mode debug.

Faites un recherche pour build number et cliquez sur build number 7 fois.

Ensuite, faites une recherche sur Wireless debug.

Cliquez sur wireless debug en bas.

![](./img/wirelessDebug.png)

Acceptez les debug.

![](./img/acceptDebug.png)

# Validez votre device (simulator)

    adb devices

Votre device devrait être visible (device, non pas offline).

Si vous avez plusieurs devices. Repartez le serveur.

    adb kill-server
    adb start-server

3. Il est maintenant possible de déployer votre application sur votre émulateur s'il n'est pas offline.

4. Fermer le simulateur lorsque vous avez terminer les tests.

![](./img/fermerSim.png)
