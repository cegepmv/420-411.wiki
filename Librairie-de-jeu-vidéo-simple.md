Dans l'optique de faire un jeu dans avec un temps limité, voici une section de documentation pour vous aidez à faire le jeu en Javascript. Pour se faire, PixiJS est mon choix de librairie pour vous montrer quelques trucs pour faire un jeu simple. 

# Limitation pour intégration avec objet connecté (sans serveur)
Il n'est pas nécessaire d'avoir un serveur d'application pour l'exécuter contrairement à certain de ses concurrents. 

# Suivre le tutoriel pour un démarrage
https://pixijs.com/8.x/guides/basics/getting-started

## Inclure la librairie dans votre html
<script src="https://pixijs.download/release/pixi.min.js"></script>

### v7
<script src="https://cdn.jsdelivr.net/npm/pixi.js@7.x/dist/pixi.min.js"></script>

## Initialiser votre PIXI.Application
Déterminer la configuration de base de votre jeu, la résolution de l'écran du jeu.

const app = new PIXI.Application({ width: resolutionX, height: resolutionY, backgroundColor: 0x1099bb });

## Créer un espace dans votre html pour le jeu
> <div id="pixi-container"></div> 

Ajouter les librairies après le div.

## Ajouter la view au container
> document.getElementById('pixi-container').appendChild(app.view);

## Charger le fond d'écran avec un sprite répété
https://github.com/Alan01252/pixi-tilemap-tutorial

## Choisir un sprite (lutin) ou un tileset
![](https://img.craftpix.net/2023/04/Grassland-Top-Down-Tileset-Pixel-Art3.webp)

Charger avec un promise l'image à l'aide de Asserts.load.

> const texturePromise = PIXI.Assets.load('img/imgGround.png');
> texturePromise.then((resolvedTexture)=> {



## Positionner vos items dans l'écran (2D)
> sprite.x = 20;
> sprite.y = 30;

# Architecture
https://pixijs.com/8.x/guides/basics/architecture-overview

# Planification
1. Testez le jeu avec la configuration minimale sans objet connecté.
2. Testez le contrôle avec l'objet connecté.
3. Ajoutez des fonctionnalités à votre jeu.
4. Commitez vos changement à chaque étape validée (test fonctionnel).