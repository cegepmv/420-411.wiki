# 10 Interface mobile

Concevoir pour le mobile est devenu dans le monde d’aujourd’hui une priorité et non une option. La pratique du [Mobile-First Design](https://lagrandeourse.design/blog/actualites/techniques-de-mise-en-page-ux/) (la conception pour le mobile d’abord) permet la définition et la garantie de meilleurs parcours utilisateur, regroupant tous les terminaux de consultation. Prioriser la conception pour le mobile, notamment la conception d’application (web ou mobile) devient une pratique de plus en plus courante. Elle s’explique par le fait que nous vivons dans un monde hyper-connecté, où nos smartphones et tablettes nous suivent partout où l’on va.

![iOS 17](https://developer.apple.com/assets/elements/icons/ios-17-num/ios-17-num-96x96_2x.png)

![iOS 18](https://developer.apple.com/assets/elements/icons/ios-18-num/ios-18-num-96x96_2x.png)

# 10.1 iOS

[iOS](https://en.wikipedia.org/wiki/IOS) est un système d'exploitation mobile développé par [Apple Inc.](https://en.wikipedia.org/wiki/Apple_Inc.) Il a été publié pour la première fois en tant que [iPhone OS](https://en.wikipedia.org/wiki/IPhone_OS_1) en juin 2007, en même temps que le premier iPhone (https://en.wikipedia.org/wiki/IPhone_(1st_generation)).

![Logo Android](https://logos-world.net/wp-content/uploads/2021/09/Android-Logo-500x281.png)

# 10.2 Android

Android Inc était une petite startup fondée en 2003 en Californie par Rich Miner, Nick Sears, Chris White et Andy Rubin. La modeste entreprise avait pour vocation d’améliorer le système d’exploitation des caméras afin de rendre les utilisateurs et utilisatrices moins dépendants de la taille de leurs cartes de stockage. L’idée n’a jamais vraiment pris et les équipes ont dû changer de stratégie.

Le secteur du téléphone étant en pleine expansion, la nouvelle vision était de proposer une plateforme gratuite, contrairement aux grands acteurs du milieu de l’époque. Une idée qui semble avoir plu à Google, puisque le géant a racheté Android en 2005. Le développement de l’OS continue et se base sur Linux afin de le rendre facilement accessible et disponible auprès d’entreprises tierces (comme des constructeurs de téléphones), sans avoir à y investir un sou.

## 10.3 Popularité d'Android et iOS

Selon les statistiques établies par Statista Research Department, le nombre d’applications mobiles disponibles sur le Play Store pour les utilisateurs d’Android s’élève à quelque 3,4 millions **d’applications**, tandis que l’App Store d’Apple met à la disposition des utilisateurs de la pomme 2,2 millions applications à télécharger sur leurs appareils.

https://explodingtopics.com/blog/iphone-android-users

## 10.4 Versions API

Android met sur le marché à tous les ans une version majeure de leur plateforme. En date d'aujourd'hui, la version 15 Vanilla Ice Cream est la plus récente. La version Android 16 est en bêta.

![Logo Android](https://developer.android.com/static/about/versions/16/images/android-16-logo.svg?hl=fr)

Le système Android assure aux applications une compatibilité ascendante. Cela signifie qu'une application faite pour fonctionner sur version minimale d'Android fonctionnera sur toutes les version Android supérieures. Par contre, certaines limitations sont rencontrés si on décide de développer avec des anciens API pour être compatible avec le plus grand nombre de téléphone sur le marché. Par exemple, si vous utilisez des anciennes versions, les librairies OpenGL ne seront pas optimales si vous faites un jeu.

https://developer.android.com/about/versions?hl=fr

## 10.5 Android Studio

Pour faire une application Android, il vous faut créer un projet sur votre ordinateur à l'aide d'une application comme Android Studio ou tout autre IDE qui utilise le plug-in ADT (Android Developer Tools). Vous aurez également à choisir un émulateur pour tester vos applications. Votre projet sera relié à une version d'Android (12, 13, 14 ou 15). Le langage le plus populaire en ce moment pour faire une application Android est Kotlin. Vous pouvez aussi utiliser Java.

Il est également possible d'utiliser un framework pour créer votre application. Dans le cours, nous allons explorer React Native avec Expo.

### 10.5.1 Kotlin

Kotlin est un langage de programmation orienté objet et fonctionnel, avec un typage statique qui permet de compiler pour la machine virtuelle Java,
JavaScript, et vers plusieurs plateformes en natif. Google suggère fortement d'utiliser Kotlin pour le développement de nouvelle application Android. Il est aussi possible de faire une application Android avec Java, C et C++.

### 10.5.2 Activité

Vous aurez à choisir le type d'activité pour votre application et son nom qui lui sera propre (avec le nom de package). Google permet de choisir parmi ces activités: Basic Activity, FullScreen Activity, Google Map Activity, Setting Activity, Tabbed Activity, etc.

### 10.5.3 Liste Activités

https://www.geeksforgeeks.org/different-types-of-activities-in-android-studio/

### 10.5.4 Layout

Une mise en page (layout) définit la structure d'une interface utilisateur dans votre application, par exemple dans une [activité](https://developer.android.com/guide/components/activities?hl=fr). Tous les éléments de la mise en page sont créés à l'aide d'une hiérarchie d'objets [View](https://developer.android.com/reference/android/view/View?hl=fr) et [ViewGroup](https://developer.android.com/reference/android/view/ViewGroup?hl=fr). Il est possible de les définir dans un fichier xml ou dans votre code (via les objets View).

### 10.5.5 Intent

Une intention (Intent) dans le système d'exploitation Android est un mécanisme qui permet aux utilisateurs de coordonner les fonctions de différentes activités pour accomplir une tâche.

### 10.5.6 Gradle

Gradle est un outil de construction automatisé. Il permet d'automatiser toutes les étapes d'un projet, de sa construction à son déploiement en passant par l'exécution des tests et ne se limite pas à ses étapes.

### 10.5.7 Le manifeste

Le fichier AndroidManifest.xml est le fichier de configuration pricipale de votre projet Android.

### 10.5.8 Écrans

Android classe les écrans selon leur taille de diagonale en quatre catégories: small, normal, large et xlarge. Android classe aussi les écrans selon leur densité de pixels: ldpi, mdpi, hdpi, xhdpi, xxhdpi et xxxhdpi.

### 10.5.9 Unités

dp ou dpi: Unité indépendante de la densité de l'écran (density-independen pixel).
sp ou sip: Unité dépendante de la taille préférées de police de caractères.
px: Pixel.
in: Pouce.
mm: Millimètre.

### 10.5.10 Images en fonction des densités

![](data:image/jpeg;base64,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)

# 10.6 React Native

Dans la cadre du cours, nous allons utiliser React Native. Il permet de développer des applications pour Android, iOS, web et UWP (Windows) en fournissant des contrôles d'interface utilisateur natifs et un accès complet à la plateforme native. L'utilisation de React Native nécessite de comprendre les bases de JavaScript.

https://reactnative.dev/docs/intro-react-native-components


# 10.6.1 Expo

Expo fournit un ensemble d'outils et de services qui simplifient le processus de développement d'applications React Native, permettant de passer d'une idée à une application fonctionnelle en production beaucoup plus rapidement qu'avec une configuration native standard.

https://expo.dev/


Tutoriel pour React Native avec Expo: 
https://github.com/cegepmv/420-411/wiki/D---Native-React-Comment-D%C3%A9buter


# 10.7 Objets connectés

## Callback (rappel)

Tel que vu dans nos appels avec Chromecast, il y a une promesse d'un rappel. On peut aussi se référer à une fonction _promise_ en javascript. C'est un appel asynchrone qui représente l'état courant de l'opération.

## Bluetooth avec Android

À l'aide de la librairie android.bluetooth, il est possible de scanner et de connecter des dispositifs bluetooth avec votre application mobile. Il vous faut ajouter la permission au fichier manifest et à agir en tant que serveur pour ajouter un dispositif à votre application mobile. Une méthode de rappel est également nécessaire pour le scan.

# Références

https://lagrandeourse.design/blog/concevoir-une-application-mobile-les-bonnes-pratiques-ux-ui/
https://leclaireur.fnac.com/article/336140-de-2003-a-2023-retour-sur-lhistoire-dandroid-et-comment-los-sest-impose-dans-le-monde/

# Livres

Android - Guide de développement d'application Java pour Smartphones et Tablettes, Éditions-eni, 4ième édition, Sylvain Hebuterne
