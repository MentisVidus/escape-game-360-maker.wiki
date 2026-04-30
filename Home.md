# Bienvenue dans le wiki d'Escape Game 360° Maker

**Escape Game 360° Maker** est un éditeur visuel open-source qui permet de créer des escape games en images 360° **sans aucune connaissance en programmation**. Le jeu généré tourne dans n'importe quel navigateur récent, sans installation.

Ce wiki est la documentation officielle du logiciel. Il s'adresse aux animateurs numériques, médiateurs, enseignants et bricoleurs qui veulent comprendre comment fonctionne l'outil et comment en exploiter toutes les fonctionnalités.

> **À distinguer du Guide pédagogique** : ce wiki est la *notice* du logiciel. Si vous cherchez plutôt un *atelier clé en main* avec déroulé minute par minute, scénarios prêts à l'emploi et conseils pour adapter selon le public, c'est dans le Guide pédagogique des EPN de la Manche que ça se trouve.

---

## 🚀 Démarrage rapide

L'éditeur fonctionne directement dans votre navigateur, sans rien installer.

👉 **[https://MentisVidus.github.io/escape-game-360-maker/editeur.html](https://MentisVidus.github.io/escape-game-360-maker/editeur.html)**

Quand vous arrivez sur cette page, vous tombez d'abord sur le **formulaire**.
Pour passer sur la **carte nodale** (l'interface principale, recommandée), cliquez sur le bouton **« Éditeur nodal »** en haut à droite.
À noter que la carte nodale n'est pour le moment pas disponible sur la branche principale du dépôt. Pour la tester, suivre les liens ci-dessous.
| Version | Lien | Branche / source | Statut |
|---------|------|------------------|--------|
| **Nodal map** (carte React) | [feat-nodal-map--eg360.netlify.app](https://feat-nodal-map--eg360.netlify.app/) | `feat/nodal-map` | 🟡 Branche de travail, **utilisable** — pas de chantier en cours, ce qui est livré est censé fonctionner |
| **C7.5** (chantier actuel) | [feat-c7-5-smoke-persistence--eg360.netlify.app](https://feat-c7-5-smoke-persistence--eg360.netlify.app/) | `feat/c7-5-smoke-persistence` | ⚠️ **Instable** — branche de développement active, peut casser à tout moment |
---

## 📚 Comment utiliser ce wiki

Le wiki est organisé en **trois grandes sections**, parce que l'outil propose deux interfaces qui partagent le même moteur de jeu.

### Section commune — fonctionne pareil dans les deux interfaces

Ces pages décrivent les concepts et fonctionnalités du logiciel, indépendamment de l'interface utilisée.

- **[Concepts fondamentaux](Concepts-fondamentaux)** — scène, action, hotspot, objet, inventaire
- **[Référence des actions](Reference-des-actions)** — Msg, Pick, Goto, Selector, Req, Pwd
- **[Paramètres globaux](Parametres-globaux)** — timer, scènes de fin, inventaire, audio, popups
- **[Médias : images 360° et audio](Medias)** — formats acceptés, hébergement, bonnes pratiques
- **[Génération et export](Generation-et-export)** — index.html, ZIP web, sauvegarde
- **[Limites connues](Limites-connues)** — ce que l'outil ne sait pas (encore) faire
- **[FAQ](FAQ)** — questions fréquentes

### Section interface formulaire (DOM + Drawflow)

Cette interface est l'historique de l'éditeur. C'est celle de la branche `main`. Elle est encore disponible et fonctionnelle, et reste utile pour certains paramètres globaux qui n'ont pas encore migré vers la nodale.

- **[Vue d'ensemble du formulaire](Editeur-formulaire-vue-densemble)**
- **[Créer une scène et un hotspot](Editeur-formulaire-scene-et-hotspot)**
- **[Le panneau Drawflow (visualisation)](Editeur-formulaire-drawflow)**

### Section interface nodale (React)

Cette interface est l'**éditeur principal**. C'est celle qui est destinée à devenir, à terme, la seule interface d'édition.

- **[Vue d'ensemble de la nodale](Editeur-nodal-vue-densemble)**
- **[Créer scène et hotspot dans la nodale](Editeur-nodal-scene-et-hotspot)**
- **[Emboîtement REQ / PWD / Selector](Editeur-nodal-emboitement)**
- **[Satellites et popup d'apparence](Editeur-nodal-satellites)**
- **[Sauvegarde .escapegame et chargement](Editeur-nodal-sauvegarde)**

---

## 🧭 Quelle interface utiliser ?

| Vous voulez… | Allez sur… |
|---|---|
| Créer un nouveau jeu de zéro | **La nodale** (bouton « Éditeur nodal » en haut à droite) |
| Régler le timer, les scènes de victoire/défaite, l'inventaire personnalisé, la musique globale | **Le formulaire** (pour le moment — ces réglages migreront bientôt vers la nodale) |
| Avoir une vue d'ensemble de votre projet sous forme de graphe | **La nodale** |
| Générer le jeu, sauvegarder, charger un projet | Les deux interfaces ont les boutons |

> ℹ️ **Source de vérité** : sur la version nodale, la carte est la source de vérité. Quand vous modifiez la nodale, le formulaire se met à jour automatiquement. Quand vous modifiez le formulaire, c'est l'inverse — mais cette projection inverse n'est pas garantie pour l'avenir. **Préférez la nodale dès que possible.**

---

## 📦 Le projet

- **Code source** : [github.com/MentisVidus/escape-game-360-maker](https://github.com/MentisVidus/escape-game-360-maker)
- **Auteur** : Renald Gauthier
- **Licence** : Creative Commons BY-SA 4.0 (le code peut être réutilisé, modifié et redistribué tant que la mention d'auteur est conservée et que la même licence est appliquée).
- **Branches actives** :
  - `main` — version « formulaire seul », correspond à la documentation pédagogique V1
  - `feat/nodal-map` — chantier nodale React, branche d'intégration
  - `feat/c7-5-smoke-persistance` — branche la plus à jour au moment de la rédaction de ce wiki
