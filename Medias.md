# Médias : images 360° et audio

Cette page rassemble tout ce qu'il faut savoir sur les **fichiers** que vous allez intégrer dans votre escape game : images 360°, sons d'ambiance, effets sonores, musique de fond.

## Formats acceptés

### Images 360°

- **JPG / JPEG** — recommandé, plus léger
- **PNG** — accepté, plus lourd

L'image doit être en **projection équirectangulaire** : c'est le format que produit naturellement une caméra 360° comme la Ricoh Theta. Si vous utilisez une autre source, vérifiez bien que l'image est *plate* avec un ratio 2:1 (largeur double de la hauteur).

#### Résolution recommandée

- **4K (3840 × 1920)** : excellent compromis qualité / poids. C'est ce que produit la Ricoh Theta X par défaut.
- **5,7K (5760 × 2880)** : meilleure netteté, mais lourd à charger.
- **2K (2048 × 1024)** : suffisant pour des projections rapides ou des ateliers où le poids est critique.

#### Poids typique

- 4K en JPG qualité 80 : **2 à 4 Mo** par image. Idéal.
- 5,7K en JPG qualité 90 : **5 à 10 Mo** par image.
- PNG 4K : **15 à 25 Mo** — à éviter en ligne sauf besoin spécifique.

> 💡 **Astuce** : compressez vos JPG avant intégration. **TinyJPG**, **Squoosh** (squoosh.app) ou **GIMP / Photopea** font ça très bien. Une image de 8 Mo peut souvent descendre à 2 Mo sans perte visible — c'est important pour un jeu jouable en ligne.

### Audio

- **MP3** — universel, recommandé
- **OGG** — accepté, plus léger
- **WAV** — accepté, mais lourd, à réserver à des SFX très courts

Pour la **musique de fond** et les **ambiances**, privilégiez le MP3 ou l'OGG. Pour les **SFX ponctuels**, le WAV peut être acceptable s'il est court (< 1 seconde).

## Hébergement des médias : deux options

C'est l'un des choix les plus importants à faire **avant de commencer** votre projet. Il conditionne la taille finale de votre jeu et la façon dont vous le distribuez.

### Option 1 : médias en local (sur votre ordinateur)

Vous chargez vos images et sons directement dans l'éditeur, depuis votre disque dur. L'éditeur les embarque dans le projet.

**Avantages** :
- Pas besoin d'Internet pour jouer une fois le jeu généré
- Tout est dans un seul ZIP, facile à archiver
- Vie privée préservée — rien ne quitte votre ordinateur

**Inconvénients** :
- Le jeu généré nécessite un **petit serveur web local** pour fonctionner (les navigateurs interdisent de charger des fichiers locaux pour des raisons de sécurité — c'est ce qu'on appelle le CORS)
- Sur Windows, le ZIP téléchargé doit être **décompressé avec 7-Zip** ou équivalent — l'outil par défaut de Windows bloque souvent les fichiers venant du web
- Le jeu généré est plus lourd

**Pour lancer le jeu en local** : un fichier `.bat` est inclus dans l'export ZIP. Il lance automatiquement un serveur Python local. **Python doit être installé** sur la machine du joueur.

### Option 2 : médias en ligne (hébergement externe)

Vous hébergez vos images et sons sur un service tiers, et vous donnez les URL à l'éditeur.

**Avantages** :
- Le jeu généré tient dans un **seul fichier `index.html`**, envoyable par mail
- Pas besoin de serveur local pour jouer
- Léger à distribuer

**Inconvénients** :
- Nécessite une connexion Internet pour jouer
- Vous dépendez de la pérennité du service tiers
- Les médias doivent être en HTTPS (la plupart des services le font par défaut)

#### Services d'hébergement gratuit recommandés

| Service | Pour | Avantages | Limites |
|---|---|---|---|
| **postimages.org** | Images | Pas d'inscription, garde durablement, fournit l'URL directe | Pas idéal pour des batches énormes |
| **Imgur** | Images | Très connu, pratique | Politique parfois changeante |
| **lasonotheque.org** | Sons libres | Énorme catalogue thématique français | Pas un hébergeur — c'est une banque de sons à télécharger |
| **GitHub Pages** | Tout | Gratuit, très fiable, on peut héberger plusieurs jeux | Demande un compte GitHub et un peu de manipulation |

> 💡 **Pour les ateliers EPN** : `postimages.org` est le plus simple. Pas de compte à créer, on glisse l'image, on copie l'URL « lien direct », on colle dans l'éditeur. À la portée de tout participant.

### Choix recommandés selon le contexte

| Contexte | Option recommandée |
|---|---|
| Atelier EPN, jeu à envoyer aux participants par mail | **En ligne** (postimages) |
| Animation en salle, jeu projeté pour une équipe | **En local** (ZIP) |
| Jeu archivé pour ressortir dans un an | **En local** (ZIP, plus pérenne) |
| Production destinée à plusieurs sites distants | **En ligne** + hébergement GitHub Pages |

---

## Médias par scène

Chaque scène peut avoir, en plus de sa **photo 360°** :

- Une **ambiance sonore** : son joué en boucle pendant que la scène est active
- Un **réglage de volume** spécifique pour cette ambiance

L'ambiance change automatiquement à la transition entre deux scènes — il y a un fondu enchaîné géré par le runtime.

> 💡 **Astuce sonore** : un escape game prend une dimension supplémentaire avec des ambiances bien choisies. Un **bourdon basse fréquence** sur une scène anxiogène, un **bruit de pluie** dans un extérieur, un **ronflement de ventilateur** dans une salle informatique. Le cerveau du joueur fait le reste.

## Médias par hotspot

Chaque hotspot peut avoir un **SFX** (effet sonore) joué au moment où le joueur clique dessus.

- **URL du SFX**
- **Volume du SFX** : entre 0 et 1, relatif au canal SFX du joueur

Cas typiques : déclic de serrure, papier froissé, porte qui grince, écho de pas.

---

## 🔬 Mini-exercice : préparer ses médias pour un atelier

**Objectif** : préparer le dossier média avant l'arrivée des participants.

**Étapes** :

1. Créez un dossier sur votre ordinateur, par exemple `escape_game_atelier_du_15_avril/`.
2. Sous-dossier `images/` : déposez vos photos 360° (avant ou après l'atelier).
3. Sous-dossier `sons/` : téléchargez 3 à 5 ambiances depuis lasonotheque.org (intérieur calme, papier, déclic, porte qui grince, ambiance extérieure).
4. Compressez les JPG si nécessaire avec **Squoosh** (qualité 80).
5. Si vous avez choisi l'**option en ligne** : uploadez les images sur postimages.org, et copiez les URL dans un fichier texte pour les coller dans l'éditeur le jour J.

**Résultat attendu** : tout est prêt avant l'arrivée des participants. Vous gagnez 30 minutes le jour de l'atelier.

---

## ➡️ Pour aller plus loin

- **[Génération et export](Generation-et-export)** — produire le jeu final
- **[Paramètres globaux](Parametres-globaux)** — musique globale, opacité, popups
- **[Limites connues](Limites-connues)** — ce que l'outil ne sait pas (encore) faire avec les médias
