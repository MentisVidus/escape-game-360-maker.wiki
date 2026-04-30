# Limites connues

Cette page recense honnêtement **ce que le logiciel ne sait pas (encore) faire**, avec quand c'est possible des **contournements**. Le but n'est pas de décourager mais de vous aider à **bien choisir vos batailles** et à savoir ce qui est éventuellement à venir.

## Côté caméra et médias

### Pas de vidéo 360°

Le logiciel gère uniquement des **photos 360°**, pas des vidéos.

**Contournement** : pour simuler du mouvement, on peut prendre **plusieurs photos** d'une même scène à différents instants et utiliser des hotspots pour passer de l'une à l'autre. C'est beaucoup de travail, mais ça peut suffire pour un effet ponctuel (rideau qui s'ouvre, lumière qui s'allume).

### Une seule photo par scène

Une scène = une photo 360°. Pas moyen d'avoir plusieurs photos qu'on alterne dynamiquement sur une même scène.

**Contournement** : créer **deux scènes** différentes pour les deux états et basculer de l'une à l'autre via un `goto` invisible (hotspot conditionné à un objet caché qu'on donne automatiquement après une action).

### Pas de prévisualisation 360° dans l'éditeur

Quand vous éditez un hotspot, vous voyez ses coordonnées (longitude, latitude) mais pas où il sera réellement positionné dans la scène 360°.

**Contournement** : passez par le **jeu généré** pour vérifier les positions, en gardant l'éditeur ouvert dans un autre onglet pour ajuster.

> 📍 Une **vue de prévisualisation 360° intégrée** est dans la roadmap mais pas prioritaire pour le moment.

---

## Côté éditeur nodal

### Tous les paramètres globaux ne sont pas encore migrés vers la nodale

Au moment de la rédaction de ce wiki (chantier C7.5), les paramètres globaux suivants restent éditables uniquement via le **formulaire** :

- Timer et écrans de fin (victoire / Game Over)
- Personnalisation visuelle de l'inventaire
- Musique globale

**Contournement** : utilisez le bouton **« Formulaire »** en bas à gauche de la palette nodale pour basculer sur le formulaire et régler ces paramètres.

> 📍 La migration de ces paramètres vers la nodale est planifiée. **À terme, la nodale sera la seule interface d'édition.**

### Pas de drag & drop depuis la palette

Pour l'instant, créer un nouveau nœud (action ou scène) se fait en **cliquant** sur le bouton correspondant dans la palette de gauche, ce qui crée le nœud à un emplacement par défaut. Il faut ensuite le déplacer à la souris.

> 📍 Le drag & drop depuis la palette vers la carte est dans le chantier **C9** à venir.

### Pas de raccourcis clavier généralisés

Quelques actions ont leurs raccourcis (Échap pour fermer une popup, Entrée pour valider l'édition d'un titre), mais il n'y a pas encore de système de raccourcis clavier complet (création rapide de nœud, navigation entre nœuds...).

> 📍 Chantier **C8** à venir.

### Pas de nœuds repliables

Les nœuds occupent toujours leur place visuelle complète. Pour les gros projets, on peut être à l'étroit.

**Contournement** : utiliser les groupes selector / req / pwd pour structurer visuellement la carte. Le mode plein écran (zoom sur fenêtre dédiée) aide aussi.

---

## Côté runtime / joueur

### Pas de sauvegarde de progression robuste sur du serveur

Le moteur joueur sait sauvegarder la progression, mais cette sauvegarde se fait dans le **navigateur** (localStorage). Si le joueur change de machine, il perd sa progression.

**Contournement** : pour un escape game traditionnel, jouable d'un bloc, ce n'est pas un problème. Pour un projet pédagogique étalé sur plusieurs jours, prévoyez que les participants jouent toujours sur la même machine.

### Pas d'authentification

Le jeu est accessible à toute personne ayant le lien. Il n'y a pas de système de comptes, de scores enregistrés en base de données, etc.

### Pas de coopératif / multijoueur

Chaque joueur joue sa propre instance. Il n'y a pas de mode où plusieurs joueurs se voient mutuellement dans la même partie.

**Contournement** : en atelier physique, plusieurs participants peuvent jouer **côte à côte** devant le même écran ou en se passant la main.

### Décompression Windows

Quand le ZIP « Hébergement Web » est téléchargé sur Windows, l'outil de décompression natif **bloque souvent** les fichiers (politique « marque du web »). Symptôme : on dézippe, on lance, mais le navigateur affiche des erreurs CORS bizarres.

**Contournement** : décompresser avec **7-Zip** (gratuit, [7-zip.org](https://www.7-zip.org)). C'est documenté dans le `Lisez-moi.txt` inclus.

---

## Côté installation / hébergement

### Pas d'éditeur sur appareils tactiles

L'éditeur est conçu pour être utilisé avec **clavier + souris**. Sur tablette ou smartphone, l'usage est très inconfortable (palette nodale, popups d'édition, etc.).

**Contournement** : faire l'édition sur ordinateur, mais le **jeu généré**, lui, fonctionne très bien sur tablette ou smartphone (Pannellum est compatible tactile).

### Pas de version installable hors ligne de l'éditeur

L'éditeur est uniquement une page web hébergée sur GitHub Pages. Si l'hébergement tombe, ou si vous êtes hors ligne, vous ne pouvez pas y accéder.

**Contournement** : cloner le dépôt GitHub localement, ouvrir `editeur.html` dans le navigateur via un petit serveur local (les mêmes problèmes CORS s'appliquent — il faut un serveur).

---

## ➡️ Pour aller plus loin

- **[FAQ](FAQ)** — problèmes courants et leur résolution
- **[Génération et export](Generation-et-export)** — détails sur les exports et leurs limites
- **[Concepts fondamentaux](Concepts-fondamentaux)** — pour replacer ces limites dans le contexte global
