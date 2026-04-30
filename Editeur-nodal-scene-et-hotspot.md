# Éditeur nodal — Créer scène et hotspot

Cette page décrit comment **construire votre projet sur la carte**. Pour la sémantique des actions (que fait Msg, Pick, etc.), voir **[Référence des actions](Reference-des-actions)**. Pour les notions d'imbrication (REQ/PWD/Selector parent-enfant), voir **[Emboîtement](Editeur-nodal-emboitement)**.

## Étape 1 : créer une scène

1. Dans la palette latérale gauche, cliquez sur **« Ajouter une scène »** (section SCÈNE).
2. Un nœud vert apparaît au centre de la carte.
3. **Double-cliquez sur le titre** du nœud (ou cliquez puis tapez Entrée) pour passer en édition. Tapez le nom de votre scène (ex : *« Le bureau »*). Validez avec Entrée.

> 💡 **Astuce** : le titre est purement humain — il vous aide à vous repérer sur la carte. L'**ID interne** de la scène (utilisé en interne pour les références) est généré automatiquement et reste invisible la plupart du temps.

## Étape 2 : associer une photo 360° à la scène

1. Dans la palette, section **MÉDIAS**, cliquez sur **« Image »**. Un nœud violet **« Image »** apparaît.
2. Reliez le nœud Image au nœud de scène : sur le nœud de scène, cherchez le **handle gris au sud** (`meta-out`). Cliquez et glissez jusqu'au handle d'entrée du nœud Image.
3. Une fois la connexion établie, **cliquez sur le nœud Image** pour ouvrir sa popup d'édition. Renseignez l'URL de la photo 360° (HTTPS distant ou chemin local — voir **[Médias](Medias)**).

## Étape 3 : ajouter un hotspot

Le hotspot, dans la nodale, est en réalité un **nœud d'action** rattaché à une scène par une connexion `flow`.

### Créer le nœud d'action

1. Dans la palette, section **ACTIONS**, cliquez sur le type d'action désiré : **Msg**, **Pick**, **Goto**, **Selector**, **Req** ou **Pwd**.
2. Un nouveau nœud ambre apparaît, marqué « brouillon » ou « orphelin » (état 1).

### Rattacher le hotspot à la scène

1. Sur le nœud de scène, le **handle bleu à l'est** (`flow-out`) est l'attache des hotspots.
2. Cliquez sur ce handle et glissez jusqu'au handle d'entrée (à l'ouest, `flow-in`) du nœud d'action.
3. Une fois la connexion établie, le nœud d'action **change d'état** : il devient un **hotspot** (état 2). Visuellement, il sort du mode brouillon.

### Renommer le hotspot

Le titre par défaut du nœud (« MSG », « REQ »...) peut être remplacé par un titre humain via la **popup d'édition** : cliquez sur le nœud d'action pour ouvrir sa popup, puis modifiez le champ **« Titre du node »** en haut.

## Étape 4 : configurer l'action

Selon le type d'action, la popup d'édition propose différents champs.

### Msg — afficher un message

![Popup Msg](images/nodal_popup_msg.png)

- **Titre du node** : nom du hotspot dans la nodale
- **Corps (texte riche)** : éditeur Quill complet (gras, italique, listes, couleurs, alignement)
- **Libellé du bouton** : par défaut « OK »
- **Aperçu (popup joueur)** à droite : ce que verra le joueur, en direct

### Pick — donner un objet

![Popup Pick](images/nodal_popup_pick.png)

- **Titre du node**
- **Texte narratif** (optionnel) : message affiché lors du ramassage. Si vide, le runtime affiche « Vous trouvez quelque chose... »

> 📌 **À savoir** : la popup `pick` ne contient **pas** les champs `itemId` et `itemName`. Ces informations sont portées par un **satellite Object** rattaché au nœud Pick. Voir **[Satellites](Editeur-nodal-satellites)**.

### Goto — changer de scène

![Popup Goto](images/nodal_popup_goto.png)

- **Titre du node**
- **Texte de transition (riche)** : optionnel, affiché juste avant la téléportation
- **Libellé du bouton** : par défaut « Continuer »

> 📌 **À savoir** : la popup `goto` ne contient **pas** la cible (la scène vers laquelle on téléporte). La cible est définie par la **connexion graphique** depuis le handle `goto-out` du nœud `goto` vers la scène voulue.

### Selector — proposer des choix

![Popup Selector](images/nodal_popup_selector.png)

- **Titre du node**
- **Titre du menu** : titre affiché en haut de la popup côté joueur
- **Texte introductif (riche)** : éditeur Quill
- **Mode d'affichage** : **Boutons** (verticaux) ou **Liste déroulante** (compact)

L'aperçu lit automatiquement les **enfants directs** du selector (depuis la carte) et affiche leurs labels dans le mode choisi. Vous voyez en direct ce que verra le joueur avec les choix réels.

### Req — vérifier un objet

La popup Req permet de définir le **message d'échec** (texte affiché si l'objet n'est pas en inventaire).

> 📌 **À savoir** : la popup `req` ne contient **ni l'objet requis** (porté par un satellite Object), **ni la récompense** (qui est un nœud enfant emboîté). Voir **[Emboîtement](Editeur-nodal-emboitement)**.

### Pwd — demander un mot de passe

La popup Pwd permet de définir :

- **L'énigme** (texte enrichi affiché avant la zone de saisie) — optionnel
- **La réponse attendue** (texte) — **obligatoire** (la sauvegarde est bloquée si vide)

> 📌 **À savoir** : la popup `pwd` ne contient pas la récompense, qui est un nœud enfant emboîté. Voir **[Emboîtement](Editeur-nodal-emboitement)**.

## Étape 5 : positionner le hotspot dans la photo 360°

C'est dans le **satellite Coords Options** que se font les réglages de position et d'apparence visuelle.

Pour un hotspot, un **satellite Coords Options** est généré automatiquement et apparaît en gris sous le nœud d'action. Cliquez dessus pour ouvrir sa popup, qui contient :

- Les **coordonnées** dans la sphère (pitch / yaw)
- Un bouton **« Placer visuellement »** qui ouvre une vue 360° pour cliquer à l'endroit voulu
- L'**apparence** du hotspot (taille, couleur, bordure, image)
- Les conditions de **visibilité** (objet requis, etc.)
- Un **SFX** optionnel au clic

Voir **[Satellites](Editeur-nodal-satellites)** pour le détail.

## Étape 6 : personnaliser l'apparence du hotspot

L'apparence visuelle du hotspot (zone cliquable) est éditée via une **popup dédiée** :

![Popup d'apparence](images/nodal_popup_apparence.png)

Champs disponibles :

- **Largeur / Hauteur** en pixels
- **Forme** : carré, rectangle, cercle...
- **Couleur de fond** + **transparence**
- **Bordure** : style (solid, dashed, pointillés), épaisseur, couleur
- **Image URL** (optionnelle) : icône à afficher
- **CSS généré** : aperçu en lecture seule du code produit
- **Mode expert (CSS libre)** : pour les utilisateurs avancés qui veulent éditer directement le CSS

L'**aperçu en direct** à droite reflète vos changements.

> 💡 **Astuce** : pour les hotspots **invisibles** mais cliquables (porte invisible sur un mur, par exemple), réglez la couleur de fond avec une transparence à zéro. Le hotspot reste cliquable mais le joueur ne le voit pas — utile pour des chasses au trésor.

## Étape 7 : connecter les scènes entre elles

Pour relier deux scènes, on passe **toujours par un nœud `goto`** :

1. Créez un nœud **Goto** depuis la palette.
2. Reliez la **scène source** au `goto` : `flow-out` de la scène → `flow-in` du goto. Le goto devient un hotspot de cette scène.
3. Reliez le `goto` à la **scène cible** : `goto-out` du goto → `goto-in` de la scène cible.
4. Configurez le titre, le texte et le libellé du bouton dans la popup du goto.

## ➡️ Pour aller plus loin

- **[Référence des actions](Reference-des-actions)** — sémantique complète des six actions
- **[Emboîtement](Editeur-nodal-emboitement)** — REQ, PWD, Selector et blocs scratch
- **[Satellites et apparence](Editeur-nodal-satellites)** — coordonnées, options, objets
- **[Sauvegarde .escapegame](Editeur-nodal-sauvegarde)** — exporter / réimporter votre travail
