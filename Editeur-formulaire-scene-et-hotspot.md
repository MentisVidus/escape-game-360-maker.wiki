# Éditeur formulaire — Créer une scène et un hotspot

Cette page décrit, étape par étape, comment créer le premier contenu de votre jeu dans le formulaire. Pour la sémantique des actions (`msg`, `pick`, `req`...), voir **[Référence des actions](Reference-des-actions)**.

## Créer une scène

1. En bas du formulaire, cliquez sur **« + AJOUTER UNE NOUVELLE SCÈNE »** (gros bouton bleu).
2. Un nouveau bloc vert apparaît, contenant les champs vides d'une scène.
3. Renseignez :
   - **Titre** : nom lisible (ex : *« Le bureau de Léa »*)
   - **ID court système** : identifiant unique sans espace ni accent (ex : `bureau`)
   - **Image 360°** : URL HTTPS ou chemin local (voir **[Médias](Medias)**)
4. Optionnel : déroulez **« Paramètres optionnels »** pour configurer l'ambiance sonore, le volume, ou un timer local.

> 💡 **Astuce** : les boutons **flèches haut / bas** en haut à droite de chaque scène permettent de réorganiser l'ordre. La **première scène** du projet est par défaut la **scène de départ** vue par le joueur.

## Ajouter un hotspot

Une fois que la scène existe, on y ajoute des **points d'interaction** (les fameux hotspots).

![Détail d'un hotspot dans le formulaire](images/editeur_formulaire_hotspot_card.png)

1. Dans le bloc de la scène, cliquez sur **« + Ajouter un point d'interaction »** (bouton vert en bas du bloc).
2. Un nouveau **bloc vert clair** apparaît, c'est votre hotspot.
3. Renseignez :
   - **Titre** : nom lisible (ex : *« Boîte verrouillée »*) — utilisé en interne, pas affiché au joueur
   - **Pitch** et **Yaw** : coordonnées dans la sphère 360° (latitude / longitude)

### Positionner le hotspot visuellement

Plutôt que d'entrer manuellement les coordonnées, cliquez sur **« Placer visuellement (Pitch / Yaw) »** (le grand bouton orange). Une vue 360° s'ouvre, et vous cliquez à l'endroit souhaité dans la photo. Les coordonnées se remplissent automatiquement.

> 💡 **Astuce** : pour un hotspot sur un objet précis (poignée, post-it...), zoomez d'abord dans la vue 360° (molette) avant de cliquer. La précision sera meilleure.

### Personnaliser l'apparence

Déroulez **« Apparence du hotspot (zone cliquable) »** pour configurer :

- **Largeur / hauteur** en pixels
- **Forme** : carré, cercle, etc.
- **Couleur de fond** et **transparence**
- **Bordure** : style, épaisseur, couleur
- **Image URL** (optionnelle) : icône à afficher dans le hotspot

Un **CSS généré** est produit automatiquement à partir de ces réglages. Pour les utilisateurs avancés, un bouton **« Mode expert (CSS libre) »** permet de modifier directement le CSS.

### Choisir l'action

Le menu déroulant **« Action au clic »** propose les six types d'actions du logiciel :

| Choix dans le menu | Type d'action correspondant |
|---|---|
| Afficher message | `msg` |
| Donner un objet | `pick` |
| Changer de scène | `goto` |
| Menu de choix | `selector` |
| Vérifier un objet (énigme) | `req` |
| Énigme / Code | `pwd` |

Selon le choix, des champs supplémentaires apparaissent (texte du message, scène cible, mot de passe attendu...). Voir **[Référence des actions](Reference-des-actions)** pour le détail de chaque action.

### Récompense d'une énigme

Pour les actions `req` et `pwd`, un menu déroulant **« Récompense quand résolu »** propose les types de récompense possibles :

- Aucune (juste fermer la popup)
- Afficher un message
- Donner un objet
- Changer de scène
- Ouvrir un menu (selector)

Selon la récompense choisie, les champs adaptés apparaissent.

### Visibilité conditionnelle (optionnel)

Déroulez **« Affichage conditionnel (optionnel) »** pour configurer :

- **Objet requis** : le hotspot n'apparaît que si le joueur possède cet objet
- **Cacher si possédé** : le hotspot disparaît une fois l'objet ramassé
- **Cliquable même invisible** : permet un hotspot « fantôme »

Voir **[Référence des actions — champs communs](Reference-des-actions#champs-communs-à-toutes-les-actions)**.

### Effet sonore (optionnel)

Déroulez **« SFX (optionnel) »** pour configurer :

- **URL du son** déclenché au clic sur le hotspot
- **Volume** entre 0 et 1

## 🔬 Mini-exercice : un hotspot complet en moins de 2 minutes

**Objectif** : créer un hotspot qui donne un objet et l'afficher au joueur.

**Étapes** :

1. Sur votre scène (créez-en une si besoin), cliquez **« + Ajouter un point d'interaction »**.
2. Titre : *« Tiroir »*.
3. Cliquez **« Placer visuellement »**, cliquez sur la zone du tiroir dans la photo.
4. Déroulez **« Apparence du hotspot »**, mettez une couleur de fond visible (rouge translucide, par exemple).
5. **Action au clic** : *Donner un objet*.
6. **ID objet** : `cle_bureau`.
7. **Nom de l'objet** : *« Clé du bureau »*.
8. **Texte trouvaille** : *« Tu trouves une petite clé au fond du tiroir. »*
9. Cliquez **GÉNÉRER MON JEU**, ouvrez le `index.html` (médias en ligne) ou utilisez le ZIP, et testez !

**Résultat attendu** : en cliquant sur le hotspot rouge, le joueur voit la popup, et la clé apparaît dans son inventaire.

## ➡️ Pour aller plus loin

- **[Référence des actions](Reference-des-actions)** — toutes les actions en détail
- **[Le panneau Drawflow](Editeur-formulaire-drawflow)** — visualiser le projet
- **[Vue d'ensemble](Editeur-formulaire-vue-densemble)** — interface générale
