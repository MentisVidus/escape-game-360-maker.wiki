# Éditeur formulaire — Vue d'ensemble

L'**éditeur formulaire** est la première interface historique du logiciel. Sur la branche `main`, c'est la **seule** interface disponible. Sur les versions plus récentes, elle reste accessible mais cohabite avec la **carte nodale** (qui devient l'interface principale).

> 📍 Si vous arrivez par hasard sur le formulaire et que vous cherchez la nodale, cliquez sur **« Éditeur nodal »** en haut à droite.

## À quoi ça ressemble

![Vue d'ensemble du formulaire](images/editeur_formulaire_vue_ensemble.png)

Le formulaire est une **page web verticale** où l'on défile pour voir successivement :

1. **L'en-tête** : titre du jeu, boutons de sauvegarde/chargement, bouton « Afficher la carte »
2. **Les paramètres globaux** (accordéon repliable) — voir **[Paramètres globaux](Parametres-globaux)**
3. **Les scènes**, empilées les unes sous les autres
4. À l'intérieur de chaque scène : ses **hotspots**, eux aussi empilés
5. **Les boutons de génération** en bas de page

## L'en-tête

Quatre boutons principaux :

| Bouton | Effet |
|---|---|
| **Sauvegarder Projet (.json)** | Télécharge un fichier JSON avec votre projet (sans les médias locaux) |
| **Sauvegarder le projet (.escapegame)** | Télécharge une archive ZIP avec votre projet **et** ses médias locaux |
| **Charger Projet (.json / .escapegame)** | Recharge un projet sauvegardé précédemment |
| **Afficher la carte** | Ouvre le **panneau Drawflow** — voir **[Panneau Drawflow](Editeur-formulaire-drawflow)** |

Juste sous l'en-tête, le **titre du jeu** (champ texte libre) — il s'affichera dans le navigateur du joueur.

## La structure d'une scène

Chaque scène est un **bloc vert** dans le formulaire, qui contient :

- Un **titre** (libre, ex : « Le bureau »)
- Un **ID court système** (sans espace, sans accent, ex : `scene_1`) — utilisé en interne pour les références
- Une **URL d'image** (HTTPS distant ou chemin local)
- Un bloc **« Paramètres optionnels »** (replié par défaut) : ambiance sonore, volume, timer local
- La liste de ses **hotspots** sous le titre **« Points d'interaction »**
- Un bouton **« + Ajouter un point d'interaction »** en bas de chaque scène
- Quatre boutons en haut à droite : monter, descendre, dupliquer, supprimer

> 💡 **Astuce** : l'ID court doit être **unique** dans le projet. Il est utilisé par les hotspots `goto` pour cibler la scène. Si vous renommez l'ID après avoir créé des hotspots qui pointent dessus, ces hotspots seront cassés.

## Les boutons de génération

Tout en bas du formulaire, deux gros boutons verts :

- **GÉNÉRER MON JEU (INDEX.HTML)** — produit le jeu prêt à jouer, fichier unique.
- **Exporter le jeu (.ZIP pour Hébergement Web)** — produit le ZIP autonome avec médias inclus.

Voir **[Génération et export](Generation-et-export)** pour les détails.

## Les avantages du formulaire

Pourquoi le formulaire existe encore alors que la nodale arrive ? Quelques points le défendent :

- **Linéaire** : on lit le projet de haut en bas, du début à la fin. Pour un débutant qui découvre le logiciel, c'est rassurant.
- **Tout-en-un** : tous les paramètres globaux y sont. Sur la nodale (au moment de la rédaction), certains paramètres globaux sont encore édités via le formulaire.
- **Robuste** : c'est l'interface la plus testée, la plus stable.

## Les limites du formulaire

- **Difficile à embrasser sur les gros projets** : avec 10 scènes et 30 hotspots, on passe son temps à dérouler.
- **Pas de vue d'ensemble** : on ne voit pas qui est connecté à qui (sauf via le Drawflow).
- **Édition séquentielle** : pour modifier un hotspot d'une autre scène, il faut remonter, redescendre.

C'est pour ces raisons que la **carte nodale** a été construite. Mais pour les petits projets, le formulaire reste très efficace.

## ➡️ Pour aller plus loin

- **[Créer une scène et un hotspot](Editeur-formulaire-scene-et-hotspot)** — manipulations détaillées
- **[Le panneau Drawflow](Editeur-formulaire-drawflow)** — visualisation graphique
- **[Génération et export](Generation-et-export)** — produire le jeu final
