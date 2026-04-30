# Éditeur nodal — Sauvegarde et chargement

Cette page décrit comment **sauvegarder** votre travail dans la nodale, **recharger** un projet existant, et comprendre ce que contient un fichier `.escapegame`. Pour la **génération du jeu final** (l'export jouable), voir **[Génération et export](Generation-et-export)**.

## Le bouton « Sauver .escapegame »

Dans la palette latérale, un bouton mis en évidence : **« Sauver .escapegame »**.

Cliquez dessus, et un fichier ZIP nommé `monprojet.escapegame` est téléchargé. Ce fichier contient :

- `project.json` — l'état complet du projet (scènes, hotspots, paramètres globaux, contenus textuels, etc.)
- `map-layout.json` — la **disposition visuelle** des nœuds sur la carte nodale (positions, tailles, état des connexions)
- Les **médias locaux** (images 360°, fichiers audio) si vous en avez ajoutés depuis votre disque

> 💡 **Astuce** : sauvegardez **régulièrement** pendant un travail intensif. La nodale n'a **pas de récupération automatique** si vous fermez l'onglet par accident.

## Pourquoi `.escapegame` plutôt que `.json` ?

La nodale produit le format **`.escapegame`** parce qu'il est plus adapté aux projets en cours :

- Il **embarque les médias locaux**, pour pouvoir reprendre le projet sur une autre machine.
- Il **conserve la disposition de la carte** (`map-layout.json`), donc votre layout n'est pas perdu au rechargement.
- Il est **portable** sur clé USB.

Le format `.json` léger reste accessible via le formulaire si vous travaillez avec uniquement des médias en ligne.

## Charger un projet

Dans la palette, sous le bouton « Sauver .escapegame », cliquez sur **« Charger… »**.

Un sélecteur de fichier s'ouvre. Choisissez votre fichier `.escapegame` (ou `.json` si vous en avez un). Le projet se charge :

- Tous les nœuds, scènes, actions et satellites apparaissent sur la carte.
- Si le fichier contient un `map-layout.json`, **les positions des nœuds sont restaurées** telles que vous les aviez laissées.
- Les médias locaux sont rechargés en mémoire.

> ⚠️ **Important** : le chargement **remplace intégralement** votre projet en cours. Si vous étiez en train de travailler sur autre chose, sauvegardez avant.

## Le bouton « Formulaire »

Toujours dans la palette, un bouton **« Formulaire »** permet de **basculer sur le formulaire** sans perdre votre travail. C'est utile pour :

- Régler les paramètres globaux pas encore migrés vers la nodale (timer, scènes de victoire/défaite, inventaire personnalisé, musique globale)
- Vérifier la **cohérence** de la projection vers le format legacy (sanity check)
- Utiliser temporairement le bouton **« Générer mon jeu »** ou **« Exporter ZIP »** qui sont encore dans le formulaire au moment de la rédaction

> 📍 À terme, tous les paramètres globaux et les boutons de génération migreront vers la nodale.

## Le cycle de vie d'un projet

Voici un cycle de vie typique, du début à la fin :

1. **Création** : ouvrir l'éditeur, basculer sur la nodale, créer scènes et hotspots.
2. **Travail intermédiaire** : sauvegarder régulièrement en `.escapegame`.
3. **Test** : basculer sur le formulaire, cliquer **« Générer mon jeu »**, ouvrir le fichier généré, jouer.
4. **Itération** : revenir sur la nodale, ajuster, sauvegarder.
5. **Production** : une fois satisfait, **Exporter le jeu (.ZIP)** ou **Générer mon jeu (index.html)** selon le mode de distribution choisi.
6. **Archivage** : conserver le `.escapegame` final dans un dossier dédié — c'est lui qui permettra de modifier le projet plus tard.

## À savoir sur la projection nodale → formulaire

Sur la version actuelle, la **carte nodale est la source de vérité**. Quand vous modifiez la carte, le formulaire est **mis à jour automatiquement** en miroir.

L'**inverse** n'est pas garanti : si vous modifiez le formulaire, certains changements peuvent ne pas se refléter sur la carte (cas de bord, tendance à disparaître au fur et à mesure des chantiers).

> 💡 **Conseil** : **éditez sur la nodale** dès que vous le pouvez. Réservez le formulaire aux paramètres globaux qui n'y sont pas encore disponibles.

## Sauvegarde côté joueur (paramètre du runtime)

À ne pas confondre avec la sauvegarde de l'éditeur : le **jeu final** propose au joueur sa propre sauvegarde de progression (un emplacement, dans le navigateur, qui retient où il en est dans le jeu). Ce paramètre est configuré côté formulaire dans **« Sauvegarde progression joueur »** :

- **Désactivé** : pas de sauvegarde joueur.
- **Manuelle** (par défaut) : le joueur peut télécharger son `.escapegame` de progression et le recharger plus tard (utile pour reprendre une partie).
- **Auto** : sauvegarde automatique à chaque action.

Voir **[Paramètres globaux — Timer et écrans de fin](Parametres-globaux#timer-et-écrans-de-fin)** pour les détails.

## ➡️ Pour aller plus loin

- **[Génération et export](Generation-et-export)** — produire le jeu final
- **[Vue d'ensemble nodale](Editeur-nodal-vue-densemble)** — interface générale
- **[Médias](Medias)** — formats acceptés et hébergement
