# Éditeur nodal — Satellites et apparence

Les **satellites** sont les **petits nœuds gris** qui apparaissent automatiquement autour de vos nœuds de scène et d'action. Ils contiennent les **données contextuelles** : coordonnées, options de choix, références d'objets. Cette page décrit chacun et comment l'utiliser.

## Pourquoi des satellites ?

L'idée des satellites est de **séparer la logique narrative** (qui apparaît clairement sur la carte sous forme de nœuds principaux) **des données techniques** (coordonnées, références, options visuelles). Sans cette séparation, chaque nœud d'action serait surchargé de champs.

Les satellites sont donc des **annexes** : importants, parfois indispensables, mais qui ne polluent pas la lecture principale du graphe.

## Anatomie d'un satellite

Un satellite est :

- Un **nœud gris** (couleur uniforme, plus petit que les nœuds principaux)
- Étiqueté avec un **type** (Coords Options, Choice Options, Object)
- **Attaché au nœud parent** par une connexion `meta` (pointillé gris)
- **Généré automatiquement** dès que le nœud principal qui en a besoin est créé
- **Cliquable** pour ouvrir une popup d'édition

> 💡 **Astuce** : les satellites sont **toujours présents** dès que leur parent existe — vous n'avez pas besoin de les créer manuellement. Ils peuvent juste être déplacés visuellement pour éviter les chevauchements.

## Les trois types de satellites

### 1. Coords Options

Le satellite **Coords Options** apparaît automatiquement sous chaque **nœud d'action** rattaché à une scène (donc tout hotspot). Il porte :

- Les **coordonnées** du hotspot dans la sphère 360° (pitch, yaw)
- L'**apparence visuelle** du hotspot (taille, couleur, bordure, image, CSS)
- Les conditions de **visibilité** (objet requis, cacher si possédé, ghost click)
- L'**effet sonore** au clic (URL, volume)

C'est le satellite **le plus important** : c'est lui qui définit où et comment le hotspot apparaît dans le jeu.

> 📌 Le détail de la **popup d'apparence du hotspot** est documenté dans la page **[Créer scène et hotspot — étape 6](Editeur-nodal-scene-et-hotspot#étape-6--personnaliser-lapparence-du-hotspot)**.

### 2. Choice Options

Le satellite **Choice Options** apparaît sous chaque **action enfant d'un selector** (donc chaque choix de menu). Il porte :

- Les conditions de **visibilité du choix** (objet requis, cacher si possédé)
- L'**effet sonore** au clic sur ce choix (URL, volume)

Cela permet par exemple de masquer dynamiquement certains choix d'un menu en fonction de la progression du joueur.

### 3. Object

Le satellite **Object** apparaît sous chaque nœud **Pick** ou **Req** : il est nécessaire pour identifier l'objet d'inventaire concerné.

![Popup d'édition d'un satellite Object](images/nodal_satellite_object_popup.png)

Il porte :

- **ObjectID** : identifiant unique de l'objet (texte court sans espace, ex : `cle`, `code_planning`)
- **DisplayName** : nom affiché dans l'inventaire côté joueur (ex : *« Une simple clé »*)
- **Icône (URL)** : optionnel, image associée à l'objet

> ⚠️ **Important** : l'`ObjectID` doit être **identique** entre le `pick` qui donne l'objet et le `req` qui le vérifie. Une faute de frappe = condition cassée. C'est l'erreur la plus fréquente. Préférez des identifiants courts et explicites (`cle_bureau`, `mot_de_passe_admin`).

## Le rôle du satellite Object

Les nœuds **Pick** et **Req** ne portent **pas eux-mêmes** la référence à l'objet. C'est le satellite Object qui le fait.

| Nœud principal | Satellite Object | Effet |
|---|---|---|
| **Pick** | `ObjectID: cle_bureau` | Le joueur ramasse l'objet « cle_bureau » |
| **Req** | `ObjectID: cle_bureau` | Le hotspot vérifie que le joueur a « cle_bureau » |

Le **même `ObjectID`** dans les deux satellites = la condition fonctionne.

> 💡 **Astuce** : si vous avez plusieurs hotspots qui distribuent ou vérifient le **même** objet (ex : trois `req` sur trois portes qui demandent toutes la `cle_passe_partout`), chaque satellite Object porte simplement le même `ObjectID`. Pas de problème de duplication — le moteur considère qu'il s'agit du même objet logique.

## Manipulation des satellites

### Les déplacer

Cliquez et glissez un satellite pour le repositionner. C'est utile sur des cartes denses pour éviter les chevauchements visuels.

### Les éditer

Cliquez sur un satellite pour ouvrir sa **popup d'édition**. Modifiez les champs, validez avec le bouton **« Fermer »** ou **« Enregistrer »**.

### Les supprimer

En général, **ne supprimez pas les satellites manuellement**. Si vous supprimez le nœud parent, les satellites disparaissent automatiquement.

> ⚠️ **À savoir** : si vous supprimez un satellite **Object** d'un Pick ou d'un Req sans le remplacer, le hotspot devient incomplet. Le runtime le tolère (avec un comportement par défaut), mais la condition ne fonctionnera pas.

## L'apparence du hotspot — détails

Le **satellite Coords Options** est aussi le point d'entrée pour personnaliser l'apparence visuelle du hotspot. Cliquer dessus ouvre la popup que voici :

![Popup d'apparence d'un hotspot](images/nodal_popup_apparence.png)

### Champs disponibles

- **Largeur / Hauteur** en pixels (par défaut 120 × 120)
- **Forme** : carré / rectangle, cercle, etc.
- **Couleur de fond** + **transparence** (slider)
- **Bordure** : style (aucune, solid, dashed, pointillés), épaisseur, couleur
- **Image URL** (optionnel) : icône à afficher dans le hotspot
- **CSS généré** : aperçu en lecture seule du code produit
- **Mode expert (CSS libre)** : pour modifier directement le CSS

L'**aperçu en direct** à droite reflète vos changements en temps réel.

### Astuces de design

- Pour un hotspot **discret** : transparence à 0.2, bordure pointillée fine, couleur qui se fond dans la scène.
- Pour un hotspot **immersif** : pas de couleur de fond, juste une icône PNG transparente.
- Pour un hotspot **invisible mais cliquable** (chasse au pixel) : transparence à 0, pas de bordure. Activez l'option « Cliquable même invisible » dans la section visibilité.
- Pour des **objets à examiner** : utilisez une animation au survol (mode pulse) pour signaler que c'est interactif sans être trop voyant.

## ➡️ Pour aller plus loin

- **[Créer scène et hotspot](Editeur-nodal-scene-et-hotspot)** — création pas à pas
- **[Emboîtement](Editeur-nodal-emboitement)** — comment relier objet et énigme
- **[Référence des actions](Reference-des-actions)** — sémantique complète
