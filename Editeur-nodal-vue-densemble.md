# Éditeur nodal — Vue d'ensemble

L'**éditeur nodal** est la **carte de votre projet** : un graphe visuel où chaque scène, chaque action, chaque média devient un **nœud** que vous reliez par des flèches. C'est l'interface principale d'Escape Game 360° Maker (à terme la seule).

> 📍 Sur la branche actuelle (`feat/c7-5-smoke-persistance`), la nodale est accessible **après avoir cliqué sur « Éditeur nodal »** en haut à droite de la page d'accueil. À terme, ce sera l'écran de démarrage par défaut.

## À quoi ça ressemble

![Vue d'ensemble de la nodale en mode clair](images/nodale_apercu_petit_projet.jpg)

Trois zones principales :

1. **La palette latérale gauche** : tous les boutons pour créer des nœuds
2. **Le canvas central** : la carte elle-même, où vous travaillez
3. **Les contrôles flottants** : zoom, mini-map, alertes

La nodale se décline aussi en **mode sombre** :

![Vue d'ensemble en mode sombre](images/nodal_dark_mode.png)

## La palette latérale (gauche)

Du haut vers le bas, la palette propose :

| Section | Boutons | Effet |
|---|---|---|
| ⚙ **Paramètres globaux** | Bouton unique | Ouvre le hub des réglages globaux |
| **SCÈNE** | Ajouter une scène | Crée une scène vierge |
| **ACTIONS** | Msg, Pick, Goto, Selector, Req, Pwd | Crée un nœud d'action du type choisi |
| **MÉDIAS** | Image, Audio | Crée un nœud média à attacher à une scène ou un hotspot |
| (séparateur) | | |
| **Sauver .escapegame** | Bouton mis en valeur | Télécharge le projet complet (médias inclus) |
| **Sauvegarde avancée** | Charger…, Formulaire | Charger un projet, ou basculer sur le formulaire |

> 💡 **Astuce** : pour l'instant, cliquer sur un bouton de la palette **crée le nœud à un emplacement par défaut** sur la carte. Il faut ensuite le déplacer à la souris. Le drag & drop direct depuis la palette est planifié dans une future version.

## Les contrôles flottants

### En bas à gauche : la barre de zoom

- **+** / **−** : zoomer / dézoomer
- **⛶** (plein écran d'ajustement) : recadre automatiquement la vue pour montrer tout le projet
- **🔒** (cadenas) : verrouille la position des nœuds (utile pour éviter les déplacements accidentels)

### En bas à droite : la mini-map

Donne une **vue d'ensemble miniaturisée** de tout votre projet. Pratique pour les gros projets, vous pouvez cliquer dans la mini-map pour vous téléporter à une zone précise.

### En haut à droite : les alertes et le bascule de thème

- **⚠** (triangle d'alerte) : signale les éventuels problèmes du projet (références cassées, etc.)
- **☼ / ☾** (soleil/lune) : bascule entre **mode clair** et **mode sombre**

## Naviguer sur le canvas

| Action | Effet |
|---|---|
| **Clic gauche + glisser** sur le fond | Déplace la vue |
| **Molette** | Zoom avant / arrière |
| **Clic gauche** sur un nœud | Sélectionne le nœud |
| **Clic gauche + glisser** sur un nœud | Déplace le nœud |
| **Suppr** ou **Delete** sur un nœud sélectionné | Supprime le nœud |

## Anatomie d'un nœud

Sur la carte, chaque type de nœud a une **forme et une couleur** propres.

| Couleur | Type | Rôle |
|---|---|---|
| 🟢 **Vert** | **Scène** | Une photo 360°, point d'arrivée du joueur |
| 🟠 **Ambre** | **Action** | Un hotspot ou une étape d'action (Msg, Pick, Goto, Req, Pwd, Selector) |
| 🟣 **Violet** | **Média** | Une image ou un fichier audio attaché à une scène/action |
| ⚫ **Gris** | **Satellite** | Données contextuelles (coordonnées, options de choix, objets d'inventaire) |

Chaque nœud a un **titre en gras** (modifiable) et une **étiquette de type** en dessous (Msg, Req, Goto...).

## Anatomie d'une connexion

Trois familles de connexions, distinguées par leur couleur et leur style :

| Famille | Couleur | Forme | Sens |
|---|---|---|---|
| **flow** | Bleu | Trait plein | Scène → action (un hotspot rattaché à une scène) |
| **goto / transition** | Bleu vif, pointillé animé | Pointillé | Action `goto` → scène (changement de scène) |
| **meta** | Gris, pointillé | Pointillé | Scène/action → média ou satellite (rattachement de données) |

> 💡 **Astuce** : pour créer une connexion, **cliquez sur un handle** (le petit point coloré au bord d'un nœud) **et faites glisser** jusqu'au handle de destination. Si la connexion est invalide, rien ne se passe (refus silencieux). Si elle est valide, la flèche s'affiche.

## Les états contextuels d'un nœud action

Un même nœud d'action peut être dans **différents états** selon sa connexion :

- **État 1 — Orphelin** : le nœud est posé sur la carte, pas encore rattaché. Visuellement décoloré ou marqué « brouillon ».
- **État 2 — Hotspot** : le nœud est connecté à une scène par un edge `flow`. Il devient un vrai hotspot du jeu.
- **État 3 — Choix** : le nœud est imbriqué dans un selector parent. Il devient une option de menu.
- **État 4 — Récompense** : le nœud est imbriqué dans un parent `req` ou `pwd`. Il devient la récompense de l'énigme.

Voir **[Emboîtement REQ / PWD / Selector](Editeur-nodal-emboitement)** pour les détails.

## Les paramètres globaux

Le bouton **⚙ Paramètres globaux** en haut de la palette ouvre un **hub** :

![Hub des paramètres globaux](images/nodal_parametres_globaux.png)

Pour le moment, seule la section **« Personnalisation des popups »** est éditable directement depuis la nodale. Les sections **« Inventaire global »** et **« Audio / timer »** sont marquées « bientôt » — elles s'éditent encore via le formulaire.

> ⚠️ **Migration en cours** : tous les paramètres globaux migreront vers la nodale d'ici peu. En attendant, pour le timer, la scène de victoire/défaite, l'inventaire et la musique globale, basculez sur le formulaire via le bouton **« Formulaire »** en bas de la palette.

## ➡️ Pour aller plus loin

- **[Créer scène et hotspot](Editeur-nodal-scene-et-hotspot)** — manipulations détaillées
- **[Emboîtement](Editeur-nodal-emboitement)** — REQ, PWD, Selector et leurs blocs scratch
- **[Satellites et apparence](Editeur-nodal-satellites)** — les nœuds gris contextuels
- **[Sauvegarde .escapegame](Editeur-nodal-sauvegarde)** — sauver et recharger
