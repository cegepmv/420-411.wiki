


# Principes fondamentaux de l’interaction 
Principes inspirés du livre The design of everyday things écrit par Don Norman. <br/>Version française: Le Design des objets du quotidien. <br/><br/>
Livre disponible en français: <br/>
PDF: https://www.renaud-bray.com/Livre_Numerique_Produit.aspx?id=3310466&def=Design+des+objets+du+quotidien(Le)%2CNORMAN%2C+DONALD+A%2C9782212438338 <br/>
Papier: https://www.amazon.ca/-/fr/DON-NORMAN/dp/2212678835



## Conception centrée utilisateur (CCU) 
La conception centrée utilisateur ou CCU (HCD, Human Centered Design) est une 
approche qui place en premier les besoins, les capacités et le comportement de l’humain. 
Une conception intelligente commence par la compréhension de la psychologie et de la technologie. Elle nécessite 
également une bonne communication, surtout entre la machine et l’homme, par l’indication des actions possibles 
et de ce qui va se produire.

## Affordances
L’affordance fait référence à la relation entre un objet physique et une personne
(ou, en ce qui nous concerne, n’importe quel agent qui interagit, qu’il s’agisse d’un
animal, d’un humain, d’une machine ou d’un robot). L’affordance décrit la relation 
entre les propriétés d’un objet et les capacités de l’agent à déterminer comment l’objet peut être utilisé.

![](./img/0216-pistolet-clanche-quebec-gaz.jpg)
Pour être efficaces, les affordances et les anti-affordances doivent être « découvrables » et perceptibles. 
<br/><br/><br/><br/><br/>
![](./img/expressive.jpg)
<br/>
Un controlleur qui vous invite à le toucher avec votre main.
<br/><br/><br/><br/><br/>

![](./img/51OxJ1DhgAL.__AC_SX300_SY300_QL70_ML2_.jpg)<br/>
Exemple anti-affordance - Un cadre sur un mur de Steven Seagal

<br/><br/><br/><br/><br/>


La perception des affordances aide les gens à découvrir les actions possibles sans qu’il soit nécessaire d’afficher des consignes d’utilisation.

![](./img/btn1.jpg)
### Boutons HTML/CSS
<br/><br/><br/><br/><br/>

## Signifiants

Les affordances déterminent les actions possibles tandis que les signifiants indiquent à quel endroit l’action
doit être réalisée. Nous avons besoin des deux termes. Les signifiants doivent communiquer
correctement la finalité, la structure et le fonctionnement de l’appareil. Les signifiants sont des
indications qui prennent la forme d’étiquettes ou de dessins (par exemple avec
les instructions « Pousser », « Tirer » ou « Sortie » sur les portes).

Note: La langue des signifiants est importantes. Nous allons étudier l'internationalization (I18N) pour mettre les signifiants dans la langue de l'utilisateur.


Ce terme fait référence à n’importe quelle marque ou son, à n’importe quel
indicateur visible qui communique le comportement correct. On trouve
aussi des flèches et des dessins indiquant ce qui doit être manœuvré et dans
quelle direction.


### Signalisation

- Son pour traverse piétonnière sur un coin de rue.
- Lumière rouge pour arrêt sur une route.
- Flèche pour glisser vers la droite ou la gauche dans un album photo sur une tablette.

### i18n

L'internationalisation (aussi abrégée en "i18n") est l'ensemble des bonnes pratiques permettant à des produits ou des services d'être adaptés pour différents publics, d'une langue, d'une culture ou d'une région différente. La localisation est le processus complémentaire pour adapter un système à un public donné.

<br/>
Pour résumer :<br/><br/>
• les affordances sont les interactions possibles entre des agents (personnes, animaux, machines) et l’environnement. Certaines sont visibles, d’autres non ;<br/>
• les affordances visibles servent souvent de signifiants, mais cela peut s’avérer
ambigu ;<br/>
• les signifiants sont des indications pour préciser quelles sont les actions possibles et comment les réaliser. Ils doivent être visibles, sinon ils sont inutiles.<br/><br/>

![](./img/portes.png)


<br/><br/>

## Mapping

Le mapping est un terme technique, emprunté aux mathématiques, qui indique
la relation entre deux éléments. Supposons de nombreuses lampes au plafond
d’une classe ou d’un auditorium, ainsi qu’une rangée d’interrupteurs sur le mur
de la pièce. Le mapping de ces interrupteurs indique quel bouton contrôle
quelle lampe.
<br/><br/>
Le mapping est une notion importante pour la conception et la disposition des
commandes et affichages. Lorsqu’il fait correspondre la disposition des commandes et des appareils, il est facile de comprendre comment utiliser ces derniers. Le mapping naturel, c’est-à-dire qui utilise une correspondance spatiale, aide à
comprendre immédiatement. Il s’agit par exemple de presser le bouton du haut
pour déplacer l’objet vers le haut. 
<br/>
![](./img/mapping.jpg)
Une manette peut avoir un mapping sur mesure en fonction de la configuration de l'utilisateur.
<br/>

## Feedbacks

Le feedback – qui communique le résultat d’une action – est un concept bien
connu en science du contrôle et en théorie de l’information. Le feedback doit être pensé. Toutes les actions doivent être confirmées. Une information peu importante doit être discrète ; en revanche, lorsqu’il y a une
urgence, même les signaux importants doivent avoir des priorités.

Un mauvais feedback peut être pire qu’aucun feedback, parce que c’est perturbant, désinformant et, dans de nombreux cas,
irritant et déclencheur de stress.

Exemple de feedbacks:
- Bruit d'une action dans un jeu (tir, ouverture de porte, etc.).
- Ombre lors d'un clique de souris.
- Lumière sur dispositif lorsque l'on appuie sur celle-ci.
<br/><br/><br/><br/><br/>
![](./img/expressive.jpg)
![](./img/ExpressiveETouche_02.jpg)
Exemple d'un objet connecté à un logiciel.

## Atelier pour la semaine 1

1. Créer un projet avec une fenêtre modal
2. Ajouter les librairies i18n pour gérer plusieurs langues dans l'interface web.

## Instructions pour l'atelier

Outils utilisés:
- VSCode
- npm

1. Aller dans power shell

2. Installer create-react-app
> npm install -g create-react-app


3. Créer l'application "app411"
> npx create-react-app app411

4. Installer les librairies pour i18n
> npm install react-i18next i18next
> npm install i18next-browser-languagedetector

5. Aller dans le répertoire de l'application
> cd app411

5. Démarrer le serveur local
> npm start

6. Accès à confirmer via votre fureteur (Google Chrome ou autre)
 http://localhost:3000

7. Arrêter le serveur (optionel)
> CTRL-C, puis confirmer avec O 

8. Ouvrer le projet (dossier app411) dans VS Code

Voir documentation: 

- https://phrase.com/blog/posts/localizing-react-apps-with-i18next/
- https://www.npmjs.com/package/i18next-browser-languagedetector
- https://www.npmjs.com/package/react-i18next



