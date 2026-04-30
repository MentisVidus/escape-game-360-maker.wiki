# Concepts fondamentaux

Avant de plonger dans l'interface, voici les six notions qui structurent tout le logiciel. Une fois ces six mots en tête, le reste devient beaucoup plus simple à lire.

## 🎬 Scène

Une **scène** est une **photo 360°** dans laquelle le joueur peut regarder autour de lui. C'est l'unité de base d'un jeu : à chaque scène correspond un lieu visitable.

Un escape game contient au minimum **une scène de départ**, et généralement plusieurs scènes reliées entre elles par des transitions (`goto`).

> 💡 **Astuce** : pensez vos scènes comme des **lieux**, pas comme des **étapes**. Si votre joueur revient au même endroit après avoir résolu une énigme, il peut très bien rester sur la même scène — l'énigme ouvre simplement un nouveau hotspot ou en fait disparaître un autre.

## 📍 Hotspot

Un **hotspot** est un **point cliquable** que vous posez à un endroit précis d'une scène. Quand le joueur clique dessus, une **action** se déclenche.

Le hotspot a une position (longitude / latitude dans la sphère 360°), une apparence (texte, icône, opacité, animation au survol), et une action associée. Il peut aussi être conditionnel : visible uniquement si le joueur possède un certain objet, ou caché s'il l'a déjà ramassé.

## 🎭 Action

Une **action** est ce que **fait** un hotspot quand on clique dessus. Le logiciel propose **six types d'actions** :

| Type | À quoi ça sert |
|---|---|
| **Msg** | Afficher un message au joueur (texte enrichi, image, etc.) |
| **Pick** | Donner un objet au joueur (ajouté à son inventaire) |
| **Goto** | Téléporter le joueur vers une autre scène |
| **Selector** | Présenter une liste de choix au joueur (à la « livre dont vous êtes le héros ») |
| **Req** | Vérifier que le joueur possède un objet, puis déclencher une récompense (ou un message d'échec) |
| **Pwd** | Demander un mot de passe ou un code, puis déclencher une récompense (ou un message d'échec) |

Chaque type d'action est détaillé dans la **[Référence des actions](Reference-des-actions)**.

## 🎒 Objet

Un **objet** est un élément que le joueur peut **ramasser** (via une action `pick`) et qui s'ajoute à son **inventaire**.

Un objet a un **identifiant unique** (`itemId`), un **nom affiché** (`itemName`), et éventuellement une icône.

Les objets servent à conditionner la suite du jeu : une porte n'apparaît qu'après avoir trouvé une clé, un coffre ne s'ouvre que si on a un trousseau, etc. Ces conditions sont gérées par les actions `req` (« Vérifier qu'on a l'objet ») et par la **visibilité conditionnelle** des hotspots.

> ⚠️ **À savoir** : l'`itemId` doit être **identique** entre le hotspot qui donne l'objet (`pick`) et le hotspot qui le vérifie (`req`). Une faute de frappe et la condition ne fonctionne pas. Les identifiants courts et explicites (`cle_bureau`, `code_planning`) sont plus faciles à gérer que `obj_001`.

## 📦 Inventaire

L'**inventaire** est le panneau qui affiche, côté joueur, tous les objets ramassés. Il est entièrement personnalisable depuis les **[Paramètres globaux](Parametres-globaux)** : on peut le désactiver complètement, choisir sa position à l'écran, son apparence, l'icône à afficher.

## 🎨 Hotspot vs Action vs Objet — la confusion classique

Les trois mots se chevauchent, voici un repère mental :

- **Le hotspot, c'est le point cliquable.** Il est posé sur une scène, à une position visuelle.
- **L'action, c'est ce qui se passe au clic.** Un hotspot a toujours une action.
- **L'objet, c'est ce que le joueur peut posséder.** Il existe indépendamment des hotspots.

Un hotspot `pick` *crée* un objet. Un hotspot `req` *vérifie* un objet. L'objet, lui, vit dans l'inventaire.

---

## 🔄 Le cycle d'un escape game

Pour vous représenter comment tout ça s'articule, voici la boucle typique :

1. Le joueur arrive sur la **scène** de départ.
2. Il regarde autour de lui et clique sur un **hotspot**.
3. Le hotspot déclenche une **action** : il découvre un message, ramasse un **objet**, ou se déplace vers une autre scène.
4. L'objet ramassé entre dans l'**inventaire**.
5. Sur une autre scène, un hotspot vérifie qu'il possède cet objet (`req`) avant de débloquer la suite.
6. Et ainsi de suite jusqu'à atteindre la **scène de victoire** (ou la scène de Game Over si un timer est activé).

C'est tout. Tout le reste — texte enrichi, sons, popups personnalisées, énigmes à code — n'est qu'une variation autour de cette boucle.

---

## ➡️ Pour aller plus loin

- **[Référence des actions](Reference-des-actions)** — tous les détails sur les six types d'actions
- **[Paramètres globaux](Parametres-globaux)** — personnaliser l'apparence et le comportement du jeu
- **[Médias](Medias)** — préparer ses images 360° et ses sons
