---
name: "widget-grist"
description: "Construire ou modifier un widget personnalisé Grist (HTML/JS) hébergé sur la Forge/GitLab Pages, branché à un doc Grist via grist-plugin-api."
---

# Widget Grist custom — méthode

Méthode éprouvée pour construire/faire évoluer un widget Grist custom.

## Stack de référence
- Widget en **HTML/JS pur** (pas de framework), Chart.js pour les graphes.
- Hébergé sur la **Forge** (dépôt GitLab, GitLab Pages, fichier `public/index.html`).
- Branché au doc via **`grist-plugin-api.js`** (`grist.docApi.fetchTable`) — JAMAIS d'appel à l'API externe avec clé depuis le widget (sinon blocage **CORS**).
- Le widget a besoin de l'accès **« Full document access »** dans ses paramètres Grist pour pouvoir écrire.

## Pièges à vérifier systématiquement
1. **Noms internes ≠ noms affichés** : après un renommage, l'id interne d'une table diffère de son libellé. Toujours vérifier les vrais ids via **« Vue du code »** de Grist ; le widget appelle les ids internes.
2. **Cache navigateur** : après déploiement sur la Forge, forcer le rechargement (Cmd+Shift+R), sinon on teste l'ancienne version.
3. **Listes de choix Grist** via API : lire dynamiquement les valeurs via les métadonnées `_grist_Tables_column` plutôt que de coder les listes en dur (fallback sur listes par défaut si échec).
4. **Listes renvoyées par l'API** sous la forme `["L", ...valeurs]` : prévoir un helper type `gval` pour masquer le marqueur `"L"`.
5. **Écriture d'une colonne** : ne l'envoyer que si elle est remplie, et vérifier qu'elle existe bien dans la table **affichée** visée (sinon KeyError).
6. **Upload de pièces jointes** depuis le widget : souvent bloqué par CORS → router le dépôt via un webhook n8n qui écrit avec une clé API.

## Thème / UI
- Prévoir thème clair/sombre. En sombre, forcer la lisibilité des champs de formulaire :
  `:root[data-theme="dark"] input,select,textarea{background:#1C2A42;color:var(--ink)}`.
- Navigation par onglets « pilules », compteurs en page d'accueil : bon patron par défaut.

## Géocodage / cartes (si besoin)
- Utiliser la **Géoplateforme IGN** `https://data.geopf.fr/geocodage/search` (gratuit, sans clé, CORS OK).
- `index` valides : **`address`, `poi`, `parcel`** uniquement — PAS `municipality` (renvoie un point par défaut → toutes les communes au même endroit).
- Géocoder **dans le navigateur** avec cache `localStorage` ; bumper la clé de cache (`_v2`) si on change la logique, pour purger les mauvaises coordonnées.
- Ignorer les coordonnées (0,0) et hors bbox France (forcer le repli géocodage).
- Le géocodage par script lourd se lance **sur la machine de l'utilisateur** (allowlist réseau du conteneur Claude bloque data.geopf.fr).

## Déploiement / écriture en lot via n8n
- Écriture n8n → Grist : seul mode fiable = **Raw body + `application/json` + `JSON.stringify(...)`** (les modes « Using JSON » / « Fields Below » échouent).
- Nœuds HTTP GET de référentiels : activer **« Execute Once »** sinon erreur 429.
- Grist limite chaque écriture à **1 Mo** → découper les gros POST en paquets d'environ 100 records.

## Marqueur de version — OBLIGATOIRE

Le cache navigateur et GitLab Pages font qu'on ne sait jamais avec certitude quelle version est réellement en ligne. Chaque widget porte donc un marqueur, à deux endroits :

1. **En commentaire, première ligne du fichier** :
   `<!-- <nom-du-widget> — v<N> — <AAAA-MM-JJ> — <résumé d'une ligne du changement> -->`
2. **Visible dans l'interface**, discrètement (coin bas, gris clair, petite taille) : une constante `const VERSION = 'v<N> — <AAAA-MM-JJ>';` affichée dans un coin du widget.

L'affichage visible est le point essentiel : il permet de vérifier la version déployée **sans ouvrir le code source**, donc de distinguer immédiatement « le correctif ne marche pas » de « le navigateur sert encore l'ancienne version ».

Règles : incrémenter `N` à **chaque** déploiement, sans exception ; ne jamais réutiliser un numéro ; garder les deux endroits synchronisés.

## Emplacement des clones — ne jamais redemander
- Tous les clones Forge sont sur le Mac de l'utilisateur : `<dossier-grist>/widgets/` (un sous-dossier par dépôt).
- Toujours travailler dans ce dossier (accès dossier du Mac), sans demander le chemin.
- En fin de modification, donner les commandes à coller : `cd "<clone>"` puis `git add … && git commit -m "vN : …" && git push`.

## Méthode de travail
1. Partir du schéma de données (tables, ids internes réels).
2. Réutiliser un widget existant comme modèle de référence pour la mécanique `grist-plugin-api`.
3. **Travailler dans le clone git du dépôt**, seule version de référence — jamais sur une copie intermédiaire, source de dérive. Préférer des modifications ciblées à une réécriture complète : sur un fichier de plusieurs milliers de lignes, réécrire tout pour un détail est lent et introduit des régressions.
   **Le téléversement par l'interface web de la Forge est proscrit** : il rend le clone obsolete sans signe visible, et la modification suivante écraserait silencieusement ce changement. En cas de doute sur la fraîcheur du clone, `git pull` avant d'éditer.
   Vérifier où le fichier est réellement servi : le `.gitlab-ci.yml` du dépôt dit ce qui est publié et sous quel nom (certains dépôts servent `public/index.html`, d'autres copient des fichiers de la racine sans les renommer). C'est aussi lui qui donne les URL de vérification.
4. **Incrémenter le marqueur de version** avant de pousser.
5. Déployer (push → GitLab Pages), vider le cache (Cmd+Shift+R), **vérifier le marqueur affiché** : s'il n'a pas changé, c'est le cache ou le déploiement, pas le code.
6. Tenir le README du dépôt à jour.
