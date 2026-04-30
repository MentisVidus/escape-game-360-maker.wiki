# Éditeur nodal — Emboîtement REQ / PWD / Selector

L'**emboîtement** est la mécanique qui permet de représenter visuellement les **récompenses** des énigmes (Req, Pwd) et les **choix** des menus (Selector). Au lieu d'avoir un nœud isolé qui pointerait vers un autre par une flèche, l'enfant est **physiquement contenu** dans le parent — d'où la métaphore visuelle des **« blocs scratch »**.

## La logique générale

Pour comprendre l'emboîtement, gardez en tête trois cas :

1. **Selector** : un menu qui propose des choix au joueur. Chaque **choix** est une action enfant (msg, pick, goto, req...).
2. **Req** : une vérification d'objet. Si le joueur l'a, on déclenche une **récompense** (action enfant). S'il ne l'a pas, on affiche le message d'échec (porté par la popup du Req).
3. **Pwd** : une énigme à mot de passe. Si le joueur saisit la bonne réponse, on déclenche la **récompense** (action enfant).

Dans les trois cas, l'enfant est une **action standard** (Msg, Pick, Goto, ou même un autre Req/Pwd/Selector pour des chaînes). Le **runtime** sait exécuter cette action enfant au bon moment (après validation de l'énigme, ou après clic sur le choix).

## Visuellement, à quoi ça ressemble

### Une chaîne REQ → MSG (récompense)

![Chaîne REQ avec MSG en récompense et satellites](images/nodal_popup_req.png)

Sur cette capture :

- Le nœud **REQ** (parent) est sur la gauche.
- Le nœud **MSG** (enfant, récompense) est physiquement **emboîté** sur sa droite, dans la « zone de réception » du REQ.
- Les deux satellites en bas (**Coords Options** et **Object**) restent rattachés au REQ.

Le tout forme un bloc visuel cohérent — comme une pièce de Lego à deux logements.

### Une chaîne plus longue : REQ → PWD → MSG

![Chaîne REQ → PWD → MSG](images/nodal_chaine_req_pwd.png)

Cette fois, la récompense du REQ est elle-même un PWD (énigme code). Et la récompense du PWD est un MSG (message final). Une chaîne typique : *« Si tu as la clé ET que tu connais le code, alors tu lis la note. »*

Lecture du flux :
1. Le joueur clique sur le hotspot REQ.
2. S'il a l'objet, le PWD se déclenche (saisie du code).
3. S'il saisit la bonne réponse, le MSG s'affiche.

## Comment emboîter un nœud

### Méthode

L'emboîtement se fait par **drag-and-drop** : on **glisse** le nœud enfant sur le nœud parent.

1. Créez les deux nœuds (le parent Req, et l'action qui sera la récompense — Msg par exemple).
2. **Glissez** le nœud Msg directement sur le nœud Req.
3. Si Req accepte ce type d'enfant, le nœud Msg se positionne dans la **zone d'emboîtement** du Req. Sa position devient relative au parent.
4. Ses coordonnées passent en **coordonnées relatives** au parent — quand vous déplacez le parent, l'enfant suit.

### Cibles valides

| Parent | Enfants acceptés |
|---|---|
| **Selector** | N'importe quelle action sauf un selector qui se contiendrait lui-même directement (les selectors imbriqués passent par un nœud intermédiaire) |
| **Req** | N'importe quelle action (incluant un autre Req/Pwd pour les chaînes) |
| **Pwd** | N'importe quelle action (incluant un autre Req/Pwd pour les chaînes) |

> ⚠️ **À savoir** : un nœud déjà rattaché à une scène par un edge `flow` ne peut pas être emboîté en plus dans un parent. Détachez d'abord le edge `flow`, puis emboîtez.

## Comment détacher un nœud emboîté

Au survol d'un nœud enfant, un bouton **« Détacher »** (généralement une croix ou une icône en haut à droite) apparaît. Cliquez dessus :

- Le nœud retrouve son **statut d'orphelin** (état 1).
- Sa **position absolue** est recalculée pour qu'il reste à l'écran.
- Vous pouvez ensuite le rattacher ailleurs ou le supprimer.

## Les choix d'un Selector

Pour un **selector**, chaque enfant emboîté est un **choix** affiché au joueur. L'**ordre** des choix dans la popup côté joueur suit l'ordre **vertical** des enfants dans la nodale (de haut en bas).

> 💡 **Astuce** : pour réordonner les choix, déplacez les nœuds enfants verticalement à l'intérieur du parent selector.

### Cas spécial : sous-menus

Un selector peut contenir un autre selector comme enfant — c'est un **sous-menu**. Côté joueur, cliquer sur ce choix ouvre le sous-menu dans la **même popup** (avec un bouton « Retour »). Pratique pour des structures type **boîte mail** ou **terminal** :

- Selector racine = liste des dossiers (Inbox, Spam, Brouillons)
- Sous-selector = liste des messages dans le dossier
- Choix message = action `msg` qui affiche le contenu

## Cas d'usage concrets

### Une porte qui s'ouvre avec une clé

- **Hotspot** : Req (sur la porte)
- **Satellite Object** : `cle_porte`
- **Récompense** (enfant emboîté) : Goto vers la scène suivante

### Un coffre qui demande un code

- **Hotspot** : Pwd (sur le coffre)
- **Réponse attendue** : `1986`
- **Récompense** (enfant emboîté) : Pick (donne l'objet « Document secret »)

### Un terminal informatique

- **Hotspot** : Pwd (sur le terminal)
- **Réponse attendue** : `admin123`
- **Récompense** : Selector imbriqué qui propose des actions (« Lire les mails », « Désactiver l'alarme », « Imprimer le rapport »)

### Une enquête à indices multiples

- **Hotspot** : Req (sur le journal du commissaire)
- **Objet requis** : `loupe`
- **Récompense** : Req imbriqué
  - **Objet requis** : `note_codée`
  - **Récompense** : Pwd imbriqué
    - **Réponse attendue** : `35` (le numéro entouré sur la note)
    - **Récompense** : Msg final qui révèle l'identité du coupable

## Limites de l'emboîtement

- **Profondeur visuelle** : 2 ou 3 niveaux d'imbrication restent lisibles. Au-delà, le bloc scratch devient grand et difficile à parcourir.
- **Pas d'aperçu de la chaîne** : on doit ouvrir chaque popup pour voir ce qu'elle contient. La structure est visible, mais le contenu textuel ne l'est pas en miniature.
- **Cycles refusés** : impossible de créer une boucle Selector → Selector → Selector qui se reboucle. Le moteur affiche un avertissement et empêche la connexion.

## ➡️ Pour aller plus loin

- **[Référence des actions](Reference-des-actions)** — toutes les actions dont leurs combinaisons
- **[Satellites et apparence](Editeur-nodal-satellites)** — Coords Options, Choice Options, Object
- **[Vue d'ensemble nodale](Editeur-nodal-vue-densemble)** — interface générale
