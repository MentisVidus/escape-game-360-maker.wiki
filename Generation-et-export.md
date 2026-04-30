# Génération et export

Une fois votre jeu construit dans l'éditeur, il faut **générer le fichier final** que le joueur va lancer. Cette page explique les trois formats d'export, leurs différences, et lequel choisir selon votre contexte.

## Vue d'ensemble : trois formats, deux usages

| Format | Usage | Connexion requise |
|---|---|---|
| **`index.html` seul** | Jeu prêt-à-jouer, médias en ligne | Oui (chargement de Pannellum + médias) |
| **ZIP « Hébergement Web »** | Jeu autonome avec médias inclus | Non (serveur local nécessaire pour jouer) |
| **`.escapegame`** | Sauvegarde de **travail** (projet éditeur) | — (pas jouable, à recharger dans l'éditeur) |

> ⚠️ **Ne confondez pas export et sauvegarde** ! Le fichier `index.html` généré est le **jeu final** : il ne peut **pas** être rechargé dans l'éditeur. Pour conserver votre travail et pouvoir y revenir, utilisez la **sauvegarde** (`.json` ou `.escapegame`, voir plus bas).

---

## Générer le jeu : `index.html` seul

C'est l'export **le plus simple** : un seul fichier HTML, qu'on peut envoyer par mail ou déposer où on veut.

### Bouton

**« Générer mon jeu »**

### Ce qu'on obtient

Un fichier `index.html` téléchargé dans votre dossier de téléchargements. Il contient toute la logique du jeu, mais **les médias (images, sons) restent à l'extérieur** : ils sont chargés depuis leur URL d'origine.

### Cas d'usage

- Vos médias sont **tous en HTTPS** (postimages, GitHub, votre propre serveur)
- Vous voulez **distribuer** le jeu par mail ou via un lien
- Le joueur a une **connexion Internet** au moment de jouer

### À savoir

- Si votre projet contient des médias **locaux** (images stockées sur votre ordinateur), un **avertissement** s'affiche au moment de la génération. Ces médias ne fonctionneront pas chez le joueur — il faut soit les uploader en ligne, soit utiliser l'export ZIP.

---

## Exporter le ZIP « Hébergement Web »

C'est l'export **autonome** : tout est inclus, le jeu peut tourner sans Internet.

### Bouton

**« Exporter le jeu (.ZIP pour Hébergement Web) »**

### Ce qu'on obtient

Une archive ZIP contenant :

- `index.html` — le jeu
- `lib/` — la bibliothèque Pannellum (moteur 360°), embarquée en local
- `media/` — vos images et sons, copiés dans le ZIP
- `Lisez-moi.txt` — instructions pour le joueur
- Un script `.bat` (Windows) qui lance automatiquement un serveur Python local

### Cas d'usage

- Vos médias sont **locaux** (sur votre ordinateur)
- Vous voulez **archiver** le jeu durablement
- Vous **ne pouvez pas garantir** une connexion Internet chez le joueur (animation en salle isolée, atelier en milieu rural, etc.)

### ⚠️ Important : un serveur local est nécessaire

Le ZIP **ne fonctionne pas** si le joueur double-clique sur `index.html`. C'est une limitation des navigateurs (politique CORS) : ils refusent de charger des fichiers locaux pour des raisons de sécurité.

#### Pour le joueur final

1. Décompresser le ZIP avec **7-Zip** ou équivalent (l'outil par défaut de Windows bloque souvent les fichiers téléchargés depuis le web — symptôme : il refuse de décompresser même après avoir cliqué « Débloquer »).
2. Double-cliquer sur le fichier `.bat` inclus.
3. Une fenêtre noire s'ouvre et indique une adresse type `http://localhost:8000`.
4. Ouvrir cette adresse dans son navigateur (Chrome ou Firefox).
5. Jouer !
6. À la fin, fermer la fenêtre noire pour arrêter le serveur.

> ⚠️ **Prérequis** : **Python doit être installé** sur la machine du joueur. Sur la plupart des Windows récents, il l'est déjà. Sinon, [python.org](https://www.python.org) propose un installateur gratuit. Sur Linux et Mac, Python est généralement préinstallé.

> 💡 **Astuce pour les EPN** : si la machine de l'atelier n'a pas Python, vous pouvez installer **Python 3** une fois pour toutes — ça ne change rien à l'usage habituel de la machine, mais ça permet de jouer aux ZIP générés.

---

## Sauvegarder votre projet (travail en cours)

La **sauvegarde** est ce qui permet de **rouvrir** votre projet plus tard dans l'éditeur. Sans sauvegarde, fermer l'onglet = tout perdre.

### Deux formats de sauvegarde

| Format | Contenu | Quand l'utiliser |
|---|---|---|
| **`.json`** (sauvegarde légère) | Le projet seul, sans les médias | Si tous vos médias sont en URL distante |
| **`.escapegame`** (archive ZIP) | Le projet **+ les médias locaux** | Si vous travaillez avec des fichiers sur votre ordinateur |

### Boutons

- **« Sauvegarder »** → propose de choisir entre `.json` et `.escapegame`.
- **« Charger… »** → accepte les deux formats.

### Différence concrète

- Un fichier `.json` fait quelques dizaines de kilo-octets.
- Un fichier `.escapegame` peut peser plusieurs dizaines de mega-octets si vous avez des images 4K en local.

> 💡 **Bonne pratique** : sauvegardez **régulièrement** (au moins toutes les 15 minutes pendant un travail intensif). **Aucune récupération automatique** n'est prévue si vous fermez l'onglet par accident.

### Le format `.escapegame`

C'est une **archive ZIP** structurée qui contient :

- `project.json` — l'état du projet (scènes, hotspots, paramètres globaux, ...)
- `map-layout.json` *(version nodale uniquement)* — la disposition des nœuds sur la carte
- Les médias locaux dans un dossier dédié

Ce format permet d'**emporter votre projet** sur une clé USB et de le rouvrir sur une autre machine sans perdre les images.

---

## Tableau récapitulatif

| Vous voulez… | Utilisez |
|---|---|
| Tester le jeu rapidement, médias en ligne | **Générer mon jeu** (`index.html`) |
| Distribuer le jeu par mail | **Générer mon jeu** (médias en ligne) |
| Distribuer le jeu hors ligne, par clé USB | **Exporter le jeu (.ZIP pour Hébergement Web)** |
| Sauvegarder mon travail en cours, médias en ligne | **Sauvegarder → .json** |
| Sauvegarder mon travail en cours, médias locaux | **Sauvegarder → .escapegame** |
| Reprendre un projet existant | **Charger…** (`.json` ou `.escapegame`) |

---

## 🔬 Mini-exercice : un cycle complet

**Objectif** : sauvegarder, exporter, recharger.

**Étapes** :

1. Créez un mini-projet avec **2 scènes**, **1 hotspot Goto** entre les deux.
2. Cliquez **Sauvegarder → .json**. Le fichier est téléchargé.
3. Cliquez **Générer mon jeu**. Le `index.html` est téléchargé (sans médias si vous avez des images locales — l'avertissement vous le dira).
4. Rechargez la page de l'éditeur (perte volontaire de l'état).
5. Cliquez **Charger…** et sélectionnez le `.json` sauvegardé.
6. Vérifiez que vos 2 scènes sont bien réapparues.

**Résultat attendu** : vous savez maintenant boucler un cycle complet de travail — créer, sauvegarder, fermer, rouvrir.

---

## ➡️ Pour aller plus loin

- **[Médias](Medias)** — préparer les images et sons avant la génération
- **[Limites connues](Limites-connues)** — ce que l'outil ne sait pas (encore) faire à l'export
- **[FAQ](FAQ)** — problèmes courants à la génération
