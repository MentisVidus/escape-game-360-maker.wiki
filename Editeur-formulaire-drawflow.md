# Éditeur formulaire — Le panneau Drawflow

Le **panneau Drawflow** est une **vue de visualisation** du projet sous forme de graphe. Il s'ouvre depuis le formulaire et permet de **prendre du recul** sur la structure du jeu : qui est connecté à qui, quelles scènes sont des impasses, où sont les boucles narratives.

> ⚠️ **À distinguer de la carte nodale React** : le Drawflow est un **panneau de visualisation**, pas un éditeur. On y voit le projet, on peut s'y déplacer, mais on ne crée pas de nouveaux nœuds par drag & drop. La **carte nodale React**, elle, est une véritable interface d'édition (voir la section dédiée).

## À quoi ça ressemble

![Panneau Drawflow](images/editeur_formulaire_drawflow.png)

Sur cette capture, on voit un projet avec cinq scènes (Le bureau, Couloir, Laboratoire, Garage, Extérieur), reliées par des hotspots de type `scene` (changement de scène). On distingue aussi :

- Des hotspots **`msg`** (message), comme « Téléphone »
- Un hotspot **`pwd`** (énigme code), « Boîte verrouillée »
- Un hotspot **`pick`** (ramasser un objet), « Échantillon »
- Un hotspot **`selector`** (menu de choix), « Ordinateur »
- Un nœud spécial **« Renvoi »** (en violet) qui matérialise un retour vers une scène déjà visitée

## Ouvrir le panneau

Depuis le formulaire, cliquez sur le bouton **« Afficher la carte »** dans l'en-tête (bouton violet).

Une fenêtre plein écran s'ouvre, affichant votre graphe. Pour fermer, cliquez sur la croix ou utilisez la touche Échap.

## Lire le graphe

### Couleurs des nœuds

| Couleur | Type de nœud |
|---|---|
| **Vert clair** | Une **scène** |
| **Brun foncé** | Un **hotspot** rattaché à une scène |
| **Violet** | Un nœud **« Renvoi »** (alias d'une scène déjà rencontrée) |

### Lire les connexions

- Les **flèches qui entrent** dans une scène viennent des hotspots `goto` qui pointent vers elle.
- Les **flèches qui sortent** d'une scène vont vers ses hotspots.
- Un hotspot avec une **flèche sortante** est typiquement un `goto` (action de transition vers une scène).

> 💡 **Indice de cohérence** : si une scène n'a **aucune flèche entrante** (à part la scène de départ), c'est qu'elle n'est jamais atteignable par le joueur. Probablement un oubli.

## Trois modes de vue

Le panneau propose plusieurs modes d'affichage du graphe :

| Mode | Description |
|---|---|
| **Focus** | Affiche la scène sélectionnée et ses connexions directes uniquement. Double-cliquez sur un nœud pour le recentrer. |
| **Complète** | Affiche toutes les scènes et leurs connexions (vue BFS depuis la scène de départ). |
| **Acyclique** | Vue arborescente type « arbre narratif ». Les retours en arrière apparaissent comme nœuds **alias** (les Renvois). |

## Le panneau latéral d'édition

Un détail important : depuis le panneau Drawflow, vous pouvez **cliquer sur un nœud** (scène ou hotspot) pour l'éditer dans un **panneau latéral**, sans quitter la vue.

C'est exactement le **même formulaire** que dans la vue liste — il n'y a pas de duplication. Le bloc d'édition est physiquement déplacé dans le panneau, puis remis en place à la fermeture de la carte.

> 💡 **Conseil** : utilisez le panneau latéral pour affiner les **textes de transition** et les **liens entre scènes**, en ayant la vue d'ensemble du graphe sous les yeux. C'est très efficace pour vérifier la cohérence narrative.

## 🔬 Mini-exercice : vérifier la cohérence du parcours

**Objectif** : utiliser le Drawflow pour vérifier qu'aucune scène n'est isolée.

**Étapes** :

1. Créez 3 scènes avec des liens entre elles (deux hotspots `goto` au minimum).
2. Cliquez **« Afficher la carte »** dans l'en-tête du formulaire.
3. Passez en mode **Complète**.
4. Vérifiez que toutes les scènes sont reliées par au moins une flèche.
5. Si une scène est **isolée** (sans flèche qui en sort ou y entre), retournez dans l'éditeur pour créer le lien manquant.

**Résultat attendu** : vous voyez le fil narratif de votre jeu d'un coup d'œil.

## Limites du Drawflow

- **Pas d'édition graphique** : on ne crée pas de connexions par drag & drop. Tout passe par les champs des hotspots dans le formulaire.
- **Pas de visualisation des conditions** : les hotspots conditionnels (visibilité par objet, etc.) sont représentés comme des hotspots normaux. La logique conditionnelle n'apparaît pas.
- **Pas de visualisation des selectors imbriqués** : un selector apparaît comme un nœud unique, on ne voit pas ses choix internes.

C'est l'un des arguments pour **passer à la nodale React** sur les projets complexes : elle, en revanche, montre les imbrications, les satellites, les conditions.

## ➡️ Pour aller plus loin

- **[Vue d'ensemble du formulaire](Editeur-formulaire-vue-densemble)** — l'interface générale
- **[Vue d'ensemble de la nodale](Editeur-nodal-vue-densemble)** — l'éditeur graphique avancé
- **[Référence des actions](Reference-des-actions)** — pour comprendre la sémantique des nœuds
