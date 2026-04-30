# Référence des actions

Cette page est la référence complète des **six types d'actions** disponibles dans le logiciel. Chaque action est ce qui se déclenche quand le joueur clique sur un hotspot.

> 📍 Si vous découvrez le logiciel, lisez d'abord les **[Concepts fondamentaux](Concepts-fondamentaux)** pour comprendre la différence entre hotspot, action et objet.

## Vue d'ensemble

| Action | Symbole | Effet | Cas d'usage typique |
|---|---|---|---|
| **[Msg](#msg--afficher-un-message)** | 💬 | Affiche un message | Lire un post-it, voir un indice |
| **[Pick](#pick--ramasser-un-objet)** | 🎒 | Donne un objet au joueur | Ramasser une clé, prendre une lettre |
| **[Goto](#goto--changer-de-scène)** | 🚪 | Change de scène | Passer une porte, monter à l'étage |
| **[Selector](#selector--proposer-des-choix)** | 🔀 | Propose une liste de choix | Que faire ? Fouiller, partir, parler |
| **[Req](#req--exiger-un-objet)** | 🔐 | Vérifie un objet, puis récompense | Une porte n'ouvre qu'avec la bonne clé |
| **[Pwd](#pwd--demander-un-mot-de-passe)** | 🔢 | Demande un code, puis récompense | Un coffre s'ouvre avec un code |

## Champs communs à toutes les actions

Avant de détailler chaque type, voici les **champs partagés** que vous retrouverez sur tous les hotspots, quelle que soit l'action.

### Apparence du hotspot

- **Texte affiché** ou **icône** : ce que le joueur voit sur la scène (au survol et/ou en permanence)
- **Position dans la scène** : longitude et latitude dans la sphère 360°
- **Animation au survol** (mode pulse, effet visuel)
- **Opacité**, **CSS personnalisé** (mode expert)

### Effet sonore (SFX)

- **URL du SFX** : son joué au moment où le joueur clique sur le hotspot
- **Volume du SFX** : entre 0 et 1, relatif au canal SFX du joueur

### Visibilité conditionnelle

- **Objet requis** (`requiresItem`) : le hotspot n'apparaît que si le joueur possède l'objet indiqué
- **Cacher si l'objet est déjà possédé** (`hiddenIfHasItem`) : le hotspot disparaît une fois l'objet ramassé
- **Cliquable même invisible** (`clickWhenInvisible`) : permet un hotspot « fantôme », visible mais discret

> 💡 **Astuce** : combiner ces deux conditions permet de faire apparaître/disparaître les hotspots au bon moment. Une **clé** posée sur un bureau peut disparaître après ramassage (`hiddenIfHasItem: cle_bureau`). Une **porte** peut n'apparaître qu'après avoir trouvé la clé (`requiresItem: cle_bureau`).

---

## `msg` — Afficher un message

L'action la plus simple : **afficher du texte** au joueur dans une popup.

![Popup d'édition Msg avec aperçu joueur](images/nodal_popup_msg.png)

### Champs spécifiques

- **Contenu** (`bodyHtml`) : texte enrichi (gras, italique, listes, couleurs, taille, alignement). Édité avec l'éditeur Quill — toolbar complète disponible.

### Cas d'usage

- Lire un post-it, une lettre, un journal
- Décrire une ambiance, donner un indice
- Raconter un bout d'histoire entre deux scènes

### Exemple

> 🔬 **Mini-exercice** : Le post-it sur le clavier
>
> 1. Sur votre scène **Le bureau**, ajoutez un hotspot positionné sur le clavier.
> 2. Choisissez l'action **Msg**.
> 3. Dans le contenu, écrivez : *« Léa, j'ai pris ton rapport pour le faire signer. — Marc »*. Mettez « Marc » en italique.
> 4. Générez et testez : le post-it doit s'afficher quand vous cliquez sur le clavier.

---

## `pick` — Ramasser un objet

Donne un **objet** au joueur, qui s'ajoute à son **inventaire**. Un message d'accompagnement peut être affiché.

![Popup d'édition Pick avec aperçu joueur](images/nodal_popup_pick.png)

### Champs spécifiques

- **Identifiant de l'objet** (`itemId`) : code court et unique, sans espace ni accent (ex: `cle_bureau`, `code_planning`)
- **Nom affiché** (`itemName`) : nom lisible, qui apparaît dans l'inventaire (ex: « Clé du bureau »)
- **Message** (`bodyHtml`) : texte affiché au moment du ramassage. Optionnel — si vide, le runtime affiche « Vous trouvez quelque chose... »

### Cas d'usage

- Ramasser une clé, une carte, un morceau de papier
- Prendre une note importante
- Récupérer un objet caché derrière un autre

### À savoir

- Un même objet peut être donné par **plusieurs hotspots `pick`** différents (avec le même `itemId`). Le moteur gère le doublon en n'ajoutant qu'une fois l'objet à l'inventaire.
- Pour qu'un hotspot `pick` **disparaisse** une fois l'objet ramassé, configurez sa visibilité avec `hiddenIfHasItem: <itemId>`.

---

## `goto` — Changer de scène

Téléporte le joueur vers une **autre scène**. C'est ainsi qu'on relie les lieux entre eux.

![Popup d'édition Goto avec aperçu joueur](images/nodal_popup_goto.png)

### Champs spécifiques

- **Scène cible** (`target`) : l'identifiant de la scène vers laquelle on téléporte (dans la nodale, c'est la connexion graphique qui définit la cible)
- **Texte de transition** (`bodyHtml`) : optionnel, message affiché juste avant la téléportation
- **Libellé du bouton** (`buttonLabel`) : texte du bouton de validation. Optionnel — si vide, le runtime affiche « Continuer »

### Cas d'usage

- Passer une porte
- Monter un escalier
- Sortir d'un bâtiment

### Exemple de transition

> 🔬 **Mini-exercice** : Passer la porte du bureau
>
> 1. Sur la scène **Le bureau**, ajoutez un hotspot sur la porte.
> 2. Action **Goto** vers la scène **Le couloir**.
> 3. Texte de transition : *« Vous entrouvrez la porte. Le couloir est désert. »*
> 4. Libellé du bouton : *« Sortir »*

---

## `selector` — Proposer des choix

Affiche une **liste de choix** au joueur, comme dans un livre dont vous êtes le héros. Chaque choix déclenche sa propre action (qui peut être de n'importe quel type).

![Popup d'édition Selector avec aperçu joueur](images/nodal_popup_selector.png)

### Champs spécifiques

- **Titre du menu** (`title`) : titre affiché en haut de la popup
- **Introduction** (`bodyHtml`) : texte d'introduction enrichi
- **Mode d'affichage** (`displayMode`) : `buttons` (boutons verticaux) ou `dropdown` (liste déroulante compacte)
- **Choix** (`choices[]`) : la liste des options proposées au joueur

### Type de choix

Chaque choix peut déclencher une action de n'importe quel type :

| Type de choix | Effet |
|---|---|
| `msg` | Afficher un message |
| `pick` | Donner un objet |
| `scene` (= goto) | Téléporter vers une scène |
| `req` | Vérifier un objet, puis exécuter une récompense |
| `pwd` | Demander un mot de passe, puis exécuter une récompense |
| `selector` | Ouvrir un sous-menu (selectors imbriqués) |

### Cas d'usage

- *« Que voulez-vous faire ? Fouiller le tiroir / Partir »*
- *« À qui voulez-vous parler ? Léa / Marc / Personne »*
- *« Quelle clé utilisez-vous sur la serrure ? »*
- Une **boîte mail** virtuelle où chaque ligne ouvre un mail (chaque choix est un sous-menu ou un message)
- Un **terminal** d'ordinateur avec mot de passe puis menu d'actions

### Visibilité des choix

Un choix peut être conditionné par la possession d'un objet, exactement comme un hotspot :

- `requiresItem` : le choix n'apparaît que si l'objet est possédé
- `hiddenIfHasItem` : le choix disparaît si l'objet est possédé

> 💡 **Astuce** : c'est ce qui permet de faire évoluer un menu au fil du jeu. Un sélecteur de personnes à interroger peut voir ses options évoluer au fur et à mesure que vous récoltez des indices.

### Sous-menus imbriqués

Un choix peut lui-même être de type `selector`, ce qui ouvre un **sous-menu**. Le bouton « Retour » ramène au niveau précédent dans la même popup (pas d'empilement de fenêtres). Profondeur d'imbrication : illimitée en théorie, mais 2 ou 3 niveaux suffisent dans 99% des cas.

---

## `req` — Exiger un objet

Vérifie que le joueur **possède un objet précis**. Si oui, déclenche une **récompense** (autre action). Si non, affiche un **message d'échec**.

### Champs spécifiques

- **Objet requis** (`itemId`) : identifiant de l'objet attendu
- **Message si l'objet manque** (`bodyHtml`) : optionnel, fallback runtime : « Il vous manque quelque chose... »
- **Récompense** (`rewardAction`) : l'action à exécuter si le joueur possède bien l'objet

### Types de récompense

La récompense peut être :

- Un message (`msg`)
- Un nouvel objet à ramasser (`pick`)
- Une téléportation (`goto`/`scene`)
- Un menu de choix (`selector`)
- Une **autre action `req` ou `pwd`** (chaînage : on peut enchaîner plusieurs vérifications)

### Cas d'usage

- Une **porte** qui ne s'ouvre qu'avec la bonne **clé**
- Un **PNJ** qui ne parle qu'à condition de lui apporter quelque chose
- Une **vitrine** qui ne se déverrouille que si on a trouvé l'outil

### Exemple de chaîne

> 🔬 **Mini-exercice** : La porte fermée à clé
>
> 1. Créez deux scènes : **Le bureau** et **Le couloir**.
> 2. Sur le bureau, ajoutez un hotspot **Pick** sur le tiroir : il donne l'objet `cle_bureau` (« Clé du bureau »).
> 3. Toujours sur le bureau, ajoutez un hotspot **Req** sur la porte :
>    - Objet requis : `cle_bureau`
>    - Message si manque : *« La porte est fermée à clé. »*
>    - Récompense : action `goto` vers **Le couloir**
> 4. Testez : tant que vous n'avez pas ouvert le tiroir, la porte refuse de s'ouvrir.

---

## `pwd` — Demander un mot de passe

Demande au joueur de **saisir un texte** (mot de passe ou code numérique). S'il saisit la bonne réponse, déclenche une **récompense**.

### Champs spécifiques

- **Énigme** (`bodyHtml`) : optionnel — texte affiché dans la popup avant la zone de saisie. Fallback runtime : « Code : »
- **Réponse attendue** (`answer`) : la valeur que le joueur doit saisir (**champ obligatoire**)
- **Récompense** (`rewardAction`) : action à exécuter si la bonne réponse est saisie

### Comportement

- La saisie est **insensible à la casse** et les espaces de début/fin sont ignorés. *« CODE 1234 »*, *« code1234 »* et *« Code 1234 »* sont équivalents.
- La popup ne se ferme **pas** automatiquement en cas d'erreur — le joueur peut réessayer.
- Pour quitter sans répondre, le joueur clique sur le fond noir autour de la popup.

### Cas d'usage

- Un **digicode** sur une porte
- Un **coffre** avec un code à 4 chiffres
- Un **terminal** d'ordinateur avec un mot de passe
- Une **devinette** à mot unique (« Quel est le nom du chien de Léa ? »)

### Récompenses possibles

Identique à `req` : `msg`, `pick`, `goto`, `selector`, ou un nouveau `req`/`pwd` (chaînage).

> ⚠️ **À savoir** : la **réponse attendue** doit être un texte simple. N'utilisez pas de caractères spéciaux ou de mise en forme. La comparaison se fait après mise en minuscules et trim — ce qui suffit pour la plupart des cas.

---

## Imbrication et chaînage des actions

Le moteur autorise des **chaînes d'actions** complexes :

- Un `selector` peut contenir des choix de type `req` ou `pwd`, eux-mêmes avec récompense `selector` (sous-menus).
- Un `req` peut déclencher en récompense un autre `req` ou `pwd` — c'est ce qu'on appelle une **chaîne** : *« il faut la clé ET connaître le code ».*
- Un `pwd` peut déclencher en récompense un `selector` — typique d'un terminal qu'on déverrouille puis qui propose un menu d'actions.

![Exemple de chaîne REQ → PWD → MSG dans la nodale](images/nodal_chaine_req_pwd.png)

### Représentation visuelle dans la nodale

Dans l'éditeur nodal, ces imbrications sont visuellement représentées par des **blocs scratch** : la récompense est un nœud enfant **physiquement contenu** dans le nœud parent, avec une zone d'imbrication dédiée. Pour imbriquer un nœud, on le **drag-and-drop** sur le parent. Pour le détacher, un bouton « Détacher » apparaît au survol.

> 📍 Voir la page **[Emboîtement REQ / PWD / Selector](Editeur-nodal-emboitement)** pour les détails côté nodale.

---

## ➡️ Pour aller plus loin

- **[Concepts fondamentaux](Concepts-fondamentaux)** — la base du vocabulaire
- **[Paramètres globaux](Parametres-globaux)** — timer, scènes de victoire, popups
- **[Médias](Medias)** — comment intégrer images et sons
