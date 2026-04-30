# Paramètres globaux

Les paramètres globaux contrôlent le **comportement général** du jeu : le timer, les écrans de fin, l'inventaire, l'apparence des popups, et l'ambiance sonore globale.

> ⚠️ **À savoir — état actuel** : sur la version la plus récente (branche `feat/c7-5-smoke-persistance`), la **carte nodale** est l'interface principale d'édition. Cependant, les paramètres globaux suivants sont encore édités via le **formulaire** : timer, scènes de victoire / défaite, personnalisation de l'inventaire, musique globale. Pour y accéder depuis la nodale, cliquez sur **« Formulaire »** en bas à gauche de la palette, ou utilisez le bouton **⚙ Paramètres globaux** en haut de la palette pour ce qui est déjà migré. **Tous les paramètres globaux migreront prochainement vers la nodale.**

![Hub des paramètres globaux dans la nodale](images/nodal_parametres_globaux.png)

*Le hub des paramètres globaux côté nodale : seule la « Personnalisation des popups » est éditable directement depuis la carte. Les autres sections (« Inventaire global », « Audio / timer ») sont marquées « bientôt ».*

![Vue formulaire des paramètres globaux](images/editeur_formulaire_parametres.png)

*Pour tout le reste, on bascule sur le formulaire, qui propose les quatre familles de paramètres dans des sections dépliables.*

## Vue d'ensemble

Quatre familles de paramètres globaux :

| Famille | Contenu |
|---|---|
| **[Timer et écrans de fin](#timer-et-écrans-de-fin)** | Compte à rebours, scène de victoire, scène de Game Over, écrans de fin |
| **[Inventaire](#inventaire)** | Activation, position, apparence, icône |
| **[Personnalisation des popups](#personnalisation-des-popups)** | Couleurs, police, opacité du fond — applique à toutes les popups joueur |
| **[Audio global](#audio-global)** | Musique de fond, volume |

---

## Timer et écrans de fin

Le timer permet d'imposer une **contrainte de temps** au joueur. Les écrans de fin proposent une **conclusion** au jeu.

### Activer le timer

Cochez **« Activer le timer (compteur joueur) »**. Un panneau de réglages s'ouvre.

#### Mode

- **Compte à rebours** (`countdown`) : le joueur a un temps imparti pour finir. Si le temps tombe à zéro, l'écran de Game Over s'affiche.
- **Chrono croissant** (`countup`) : le temps monte, sans limite. Utile pour mesurer la performance d'une équipe sans la pénaliser.

#### Durée initiale

Nombre de secondes au démarrage. **1800** = 30 minutes. **3600** = 1 heure.

#### Démarrage automatique

- **Coché** (par défaut) : le compteur démarre dès l'arrivée sur la scène initiale.
- **Décoché** : le compteur reste figé jusqu'au **premier clic** sur un hotspot. Pratique pour laisser le temps au joueur de lire un texte d'introduction.

#### Mettre en pause pendant les popups

Si coché, le timer se met automatiquement en pause à chaque ouverture de popup (message, énigme, sélecteur, mot de passe). Le joueur n'est pas pénalisé par le temps de lecture.

> 💡 **Astuce** : pour un jeu narratif, cochez cette option. Pour un jeu de pression (« vous avez 30 minutes pour sortir »), laissez décoché.

### Scène de victoire

**Identifiant de la scène** qui déclenche l'écran de victoire. Quand le joueur **entre** dans cette scène, l'écran s'affiche automatiquement.

C'est typiquement la dernière scène du parcours : « Vous êtes sortis ».

### Scène de Game Over

**Identifiant de la scène** qui déclenche l'écran de défaite. Plusieurs façons d'y arriver :

- Le timer global tombe à zéro
- Un timer local (par scène) expire avec l'option « Game Over »
- Un hotspot `goto` dirige vers cette scène (par exemple, après une mauvaise décision narrative)

### Contenu des écrans de fin

Pour chaque écran (victoire / Game Over), vous pouvez personnaliser :

- **Titre** : grand texte affiché en haut
- **Texte enrichi** : corps de l'écran (édité avec Quill, mise en forme complète possible)
- **Libellé du bouton** : par défaut « Rejouer »

Le bouton « Rejouer » recharge automatiquement la page et redémarre le jeu.

---

## Inventaire

Si votre jeu utilise des objets (`pick`/`req`), vous voudrez probablement afficher un **panneau inventaire** au joueur pour qu'il voie ce qu'il a en sa possession.

### Activer l'inventaire

Cochez **« Afficher le panneau inventaire »**. Si décoché, les objets sont quand même gérés en interne (pour les `req`), mais le joueur ne voit pas la liste.

### Position à l'écran

L'inventaire peut être positionné dans l'un des coins ou sur un bord de l'écran. Les options proposées sont visuellement explicites (haut-gauche, haut-droite, bas-gauche, bas-droite, etc.).

### Apparence

- **Icône du bouton** : caractère, emoji ou URL d'image utilisée pour le bouton qui ouvre/ferme l'inventaire
- **Couleur de fond** du panneau
- **Couleur du texte**
- **Police** (optionnelle, suit la police globale par défaut)

> 💡 **Astuce** : pour un escape game thématique, vous pouvez utiliser une icône de **sac à dos** 🎒, de **mallette** 💼, ou de **fouille** 🔍. Les emojis fonctionnent directement.

---

## Personnalisation des popups

Les **popups** sont les fenêtres qui s'affichent au joueur (messages, énigmes, choix, transitions). Vous pouvez personnaliser leur apparence globale, ce qui donne du **caractère** à votre jeu.

![Popup de personnalisation des popups dans la nodale, avec aperçu en direct](images/nodal_popup_theme.png)

*Le hub « Personnalisation des popups » dans la nodale, avec aperçu en direct du rendu côté joueur.*

### Champs disponibles

| Champ | Effet |
|---|---|
| **Couleur de fond** | Couleur de la fenêtre |
| **Couleur du texte** | Texte du corps de la popup |
| **Police de caractères** | Appliquée à tout le jeu (popups, boutons, énigmes) |
| **Couleur du bouton de fermeture** | Et son texte |
| **Opacité du fond** | Le fond noir derrière la popup |

> 💡 **WYSIWYG** : l'éditeur de texte Quill, dans les popups d'édition, **reflète en temps réel** les couleurs et la police que vous avez choisies ici. Ce que vous voyez dans l'éditeur est ce que verra le joueur.

### Astuces de design

- **Pour un jeu sombre / thriller** : fond très foncé, texte clair, opacité élevée.
- **Pour un jeu jeunesse** : fond clair, couleurs pastel, police arrondie.
- **Pour un jeu vintage / années 80** : police monospace, couleurs verts terminal.

---

## Audio global

### Musique globale

Une **musique de fond** jouée tout au long du jeu, en boucle. Elle commence au démarrage et ne s'arrête pas (sauf en cas de pause manuelle par le joueur via le panneau de réglages).

- **URL de la musique** : un lien direct vers un fichier audio (`.mp3`, `.ogg`, `.wav`...)
- **Volume** : entre 0 et 1, par défaut 0.5

Si l'URL est vide, aucune musique de fond n'est jouée.

### Hiérarchie audio

Le runtime gère **trois canaux audio** distincts, contrôlables par le joueur :

| Canal | Source | Comportement |
|---|---|---|
| **Musique** | URL de la musique globale | Joue en continu, en boucle |
| **Ambiance** | Configurable par scène | Joue en boucle pendant la scène, change à la transition |
| **SFX** | Sur action et sur clic hotspot | Sons ponctuels au clic |

À ces trois canaux s'ajoute un **volume Master** qui règle l'ensemble.

### Réglages côté joueur

Dans le jeu généré, le joueur peut ajuster ces volumes via le bouton ⚙ en haut à droite. Ses préférences sont **mémorisées dans le navigateur** (localStorage) — il ne perd pas son réglage en rechargeant la page.

> 💡 **Bonne pratique** : utilisez la **musique globale** pour l'ambiance générale (calme, mystère), et l'**ambiance par scène** pour des marqueurs de lieu (extérieur venté, salle informatique avec ronflement de PC). Les **SFX** au clic ajoutent de la matière (porte qui grince, papier froissé, déclic de serrure).

---

## Lien rapide vers la doc des médias

Pour les détails sur les **formats audio acceptés**, où **héberger les fichiers**, et les **formats d'images 360°**, voir la page **[Médias](Medias)**.

---

## ➡️ Pour aller plus loin

- **[Médias](Medias)** — formats acceptés, hébergement, bonnes pratiques
- **[Génération et export](Generation-et-export)** — produire le jeu final
- **[Référence des actions](Reference-des-actions)** — les six types d'actions
