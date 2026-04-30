# FAQ — Questions fréquentes

Une page courte qui rassemble les questions qui reviennent souvent. Si la vôtre n'y est pas, regardez du côté de la **[Référence des actions](Reference-des-actions)** ou des **[Limites connues](Limites-connues)**.

## Démarrage

### J'arrive sur l'éditeur, je vois un formulaire — où est la carte nodale ?

Cliquez sur le bouton **« Éditeur nodal »** en haut à droite de la page. Vous basculez sur la carte. Le formulaire reste accessible via le bouton **« Formulaire »** en bas à gauche de la palette nodale.

### Faut-il créer un compte ?

Non. L'éditeur est entièrement local au navigateur. Aucune donnée n'est envoyée sur un serveur.

### Mon travail est-il sauvegardé automatiquement ?

**Non.** Si vous fermez l'onglet sans avoir sauvegardé, vous perdez tout. Sauvegardez régulièrement avec le bouton **Sauvegarder** (`.json` ou `.escapegame`).

---

## Édition

### Comment supprimer un hotspot / un nœud ?

Sélectionnez le nœud (clic) puis appuyez sur **Suppr** (ou **Delete**) au clavier. Sur la nodale, certains nœuds enfants (récompenses imbriquées) doivent d'abord être détachés via le bouton **« Détacher »** qui apparaît au survol.

### Je n'arrive pas à connecter deux nœuds dans la nodale

Vérifiez :

- Que vous reliez **un handle de sortie** (côté droit ou bas, selon le type) à **un handle d'entrée** (côté gauche ou haut)
- Que les **familles sont compatibles** : `flow` ne se connecte qu'à `flow`, `goto` qu'à `goto`, `meta` qu'à `meta`
- Qu'il n'y a pas déjà une connexion exclusive sur le handle cible (un hotspot ne peut avoir qu'un seul rattachement à la fois)

Voir **[Référence des actions](Reference-des-actions)** pour les règles complètes.

### Comment renommer un nœud ?

- **Sur une scène ou un média** : double-clic sur le titre du nœud, ou clic puis Entrée pour passer en édition. Validez avec Entrée, annulez avec Échap.
- **Sur une action** : ouvrez la popup d'édition de l'action (clic ou Entrée), modifiez le champ **Label** en haut.

---

## Médias

### Mes images sont énormes (plus de 10 Mo). Que faire ?

Compressez-les. **Squoosh** (squoosh.app), **TinyJPG** ou **GIMP** font un excellent travail. Une image 4K en JPG qualité 80 fait typiquement 2 à 4 Mo, sans perte visible. Voir **[Médias](Medias)** pour les détails.

### Quel est le meilleur service pour héberger mes images ?

Pour un usage simple : **postimages.org** (pas d'inscription). Pour un usage durable : **GitHub Pages** (gratuit, fiable, demande un compte GitHub). Voir **[Médias](Medias)** pour le tableau comparatif.

### Le son que j'ai ajouté ne se déclenche pas

Vérifiez :

- Que l'URL est bien un **lien direct** vers le fichier audio (pas une page web qui contient le son)
- Que le format est **MP3, OGG ou WAV**
- Que le **volume** n'est pas réglé à 0
- Côté joueur : que les volumes Master / SFX / Ambiance / Musique ne sont pas tous à 0 dans le panneau ⚙ (préférences mémorisées)

---

## Génération et export

### J'ai cliqué « Générer mon jeu » mais le `index.html` ne s'ouvre pas correctement

Si vous avez des **médias locaux** (depuis votre ordinateur) dans votre projet, le `index.html` seul **ne fonctionne pas** — il a besoin des fichiers que le navigateur ne sait pas charger localement. Utilisez plutôt **« Exporter le jeu (.ZIP) »**.

Si tous vos médias sont en URL distante, le `index.html` doit ouvrir directement. Vérifiez que vous avez Internet.

### Le ZIP exporté ne s'ouvre pas sur Windows

C'est probablement la **« marque du web »** : Windows bloque la décompression des ZIP venant d'Internet. Décompressez avec **7-Zip** ([7-zip.org](https://www.7-zip.org)). 

Si même 7-Zip refuse, faites un clic droit sur le ZIP → **Propriétés** → tout en bas, cochez **« Débloquer »** → OK. Puis réessayez.

### Le jeu se lance mais les images ne chargent pas

- **Médias en ligne** : vérifiez l'URL des images (la coller dans le navigateur doit afficher l'image).
- **Médias locaux** dans un export ZIP : vous avez peut-être ouvert `index.html` en double-cliquant. Lancez plutôt le `.bat` inclus pour démarrer le serveur local.

### Mon export ZIP réclame Python — comment l'installer ?

Sur Windows : [python.org/downloads](https://www.python.org/downloads). Installateur classique, **cocher « Add Python to PATH »** au moment de l'install. Sur Linux : déjà installé. Sur macOS : déjà installé sur les versions récentes.

---

## Comportement du jeu

### Le timer ne s'arrête pas pendant les popups

Vérifiez l'option **« Mettre en pause pendant les popups »** dans les paramètres globaux du timer. Voir **[Paramètres globaux](Parametres-globaux)**.

### Mon hotspot `req` dit toujours « Il vous manque quelque chose », même quand j'ai l'objet

Vérifiez que l'**`itemId`** du hotspot `pick` (qui donne l'objet) est **strictement identique** à celui du hotspot `req` (qui le vérifie). Une différence de casse, un espace en trop, un accent — et la condition est fausse. C'est l'erreur la plus courante.

### Mon mot de passe est sensible à la casse, je ne veux pas

Le moteur compare la saisie en **minuscules après trim** à la valeur attendue. Si vous mettez `« CODE 1234 »` en réponse attendue, écrivez plutôt `« code 1234 »` (en minuscules) dans l'éditeur. La saisie utilisateur sera comparée en minuscules quoi qu'il arrive.

### Le joueur a déjà résolu une énigme, comment l'empêcher de la refaire ?

Côté `pwd` : le moteur **mémorise** déjà le succès dans le navigateur, donc une énigme déjà résolue ne redemande pas le mot de passe au joueur sur la même partie.

Côté logique de jeu : utilisez `hiddenIfHasItem` pour faire disparaître les hotspots qui ont déjà servi.

---

## Pédagogie / atelier

### Combien de temps faut-il prévoir pour produire un escape game complet en atelier ?

- **Atelier découverte** : 2 heures suffisent pour un mini-jeu de 3 scènes + 4-5 hotspots.
- **Atelier projet** : compter 5 à 6 séances d'1h30 à 2h pour un projet ambitieux avec scénario, captation, retouche, intégration et tests.

Voir le **Guide pédagogique** pour le déroulé détaillé.

### Quel public est le plus adapté ?

L'outil cible en priorité un public **déjà à l'aise avec les bases du numérique** (souris, clavier, navigation web). En revanche, il fonctionne très bien pour :

- Les **ados et jeunes adultes** : excellent pour aborder game design, droit à l'image, narration interactive.
- Les **adultes** : visite virtuelle, valorisation patrimoniale.
- Les **enfants 8-12 ans** : avec un encadrement adapté, scénarios courts, énigmes visuelles.

### J'utilise un autre modèle de caméra 360° que la Theta — ça marche ?

Tant que la caméra produit des **images équirectangulaires** (ratio 2:1), oui. La Theta X est citée parce que c'est celle prêtée par le département de la Manche, mais l'éditeur ne dépend pas du modèle.

---

## ➡️ Pour aller plus loin

- **[Concepts fondamentaux](Concepts-fondamentaux)** — vocabulaire de base
- **[Référence des actions](Reference-des-actions)** — tous les détails sur les six types d'actions
- **[Limites connues](Limites-connues)** — ce que l'outil ne sait pas (encore) faire
