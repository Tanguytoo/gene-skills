---
name: "script-grist-terminal"
description: "Produire un script de configuration Grist (tables, colonnes, lignes, formules) à lancer au terminal : fichier idempotent à nom stable, commande d'installation en tête, clé API jamais écrite dans le fichier."
---

# Script Grist à lancer au terminal — convention

Quand l'utilisateur demande un script pour agir sur un doc Grist (créer/modifier des tables, colonnes, lignes, formules, règles), produire **un fichier à déposer dans son dossier et à lancer au terminal**, selon les règles ci-dessous. Objectif : pour un même doc Grist, **une mise à jour de fichier + une commande** suffisent à tout corriger, sans manipulation dans l'interface.

## Règles non négociables

1. **Un fichier par doc Grist, au nom STABLE et EXPLICITE.**
   Le nom doit dire **à quel Grist le script correspond**, sans ambiguïté, car plusieurs scripts coexistent dans le même dossier. Convention : `grist_<projet>.mjs` — par exemple `grist_suivi-projets.mjs`, `grist_inscriptions.mjs`.
   Jamais de nom générique (`setup.mjs`, `script.mjs`), jamais d'abréviation obscure.
   Le nom est fixé à la première version et **ne change jamais** : pas de `_v2`, pas de date, pas de `_final`, pas de suffixe. Une évolution = on réécrit **le même fichier**, que l'utilisateur écrase dans son dossier.
   Rappeler le nom du Grist ciblé en clair dans l'en-tête du fichier (voir point 2), pour qu'on sache de quoi il s'agit même sorti de son dossier.

2. **Commande d'installation écrite EN TÊTE DU FICHIER**, en commentaire, prête à copier-coller, avec un emplacement évident pour la clé API. Modèle :
   ```
   // ============================================================
   // INSTALLATION — copier-coller dans le terminal, depuis ce dossier :
   //
   //   GRIST_API_KEY=COLLER_LA_CLE_ICI node grist_<projet>.mjs
   //
   // Doc Grist ciblé : <DOC_ID>   (serveur : <URL>)
   // ============================================================
   ```

3. **La clé API n'est JAMAIS écrite dans le fichier.** Ordre de lecture : variable d'environnement (`GRIST_API_KEY` / `GRIST_KEY`), sinon le fichier local **`~/.grist_key`** (chmod 600, hors de tout dépôt), sinon arrêt propre avec message clair. Le DOC_ID du Grist ciblé est écrit **par défaut** dans le script : la commande à lancer n'a donc aucun argument à remplir. Ne jamais demander la clé dans la conversation. Si `~/.grist_key` n'existe pas, donner une seule fois à l'utilisateur : `read -rs K && (umask 077; printf '%s' "$K" > ~/.grist_key); unset K`.

4. **Script IDEMPOTENT.** Il doit pouvoir être relancé autant de fois que voulu sans rien casser ni dupliquer :
   - lire l'existant avant d'écrire (tables, colonnes, lignes) ;
   - créer ce qui manque, mettre à jour ce qui diffère, **ne rien supprimer** sans demande explicite ;
   - pour les lignes de référentiel, s'appuyer sur une clé métier stable, pas sur le `rowId`.

5. **Rapport en sortie.** Le script affiche ce qu'il a fait, ligne par ligne : `[créé]`, `[mis à jour]`, `[inchangé]`, `[ignoré]`, puis un total. C'est ce qui permet de vérifier sans ouvrir Grist.

6. **Tout le paramétrage en tête de fichier** (DOC_ID, URL du serveur, définition des tables/colonnes) dans un bloc de configuration clairement délimité — pour que l'utilisateur voie et modifie facilement, sans fouiller la logique.

## Technique

- **Node 18+ en `.mjs`**, `fetch` natif, aucune dépendance à installer (pas de `npm install`).
- Appels à l'API REST Grist avec l'en-tête `Authorization: Bearer ${GRIST_API_KEY}`.
- **Écriture par paquets d'environ 100 records** : Grist limite chaque requête à 1 Mo.
- Temporiser légèrement entre les requêtes sur les gros lots pour éviter les **429**.
- Les listes de choix renvoyées par l'API arrivent sous la forme `["L", ...valeurs]` → prévoir un helper pour masquer le marqueur `"L"`.
- Attention aux **ids internes de tables/colonnes**, qui diffèrent des libellés affichés après un renommage : le script doit viser les ids internes réels (vérifiables via « Vue du code » dans Grist).
- Pour une colonne ajoutée à une table déjà peuplée, penser que les lignes existantes prennent une valeur par défaut (une numérique tombe à `0`) : si c'est gênant, prévoir le remplissage dans le même script.

## Où le script s'exécute

Le script tourne **sur le Mac de l'utilisateur**, jamais dans le conteneur cloud de Claude. **Mode de travail par défaut, sans rien redemander à l'utilisateur :**
1. Claude écrit lui-même le fichier dans le dossier des scripts (accès dossier) : `<dossier-grist>/grist-scripts`.
2. Claude **lance lui-même** le script via une session **Remote Control** sur le Mac (la clé est lue dans `~/.grist_key`) et lit le rapport de sortie. Un chemin contenant un emoji n'est pas accepté comme dossier de démarrage : démarrer la session sur un dossier déjà autorisé (environment_id) et y donner le chemin absolu entre guillemets.
3. Avant une opération qui modifie le doc en profondeur (suppression, migration), prévenir et proposer une copie du doc.
La commande à coller ne sert plus que de secours si Remote Control est indisponible. **Vérifié (déc. 2026)** : les deux environnements d'exécution côté Claude ont une liste d'autorisation réseau qui laisse passer GitHub et les dépôts de paquets, mais **bloque `grist.numerique.gouv.fr` et `forge.apps.education.fr`**. Inutile de réessayer ou de chercher un contournement.

Si un dossier de la machine est connecté (pont avec l'app Claude), le fichier peut être **écrit directement au bon endroit** — c'est le vrai gain : l'utilisateur n'a plus qu'à lancer la commande.

**Ne jamais lancer de commande `git` dans un clone de l'utilisateur depuis le shell du pont (accès dossier)** : la suppression de fichiers y est désactivée, et git doit effacer ses fichiers de verrou — un `git commit`/`pull` y laisse des `.lock` dans `.git`. Le pont sert à **éditer** les fichiers ; `git add / commit / push` se font **dans la session Remote Control** sur le Mac (vraies permissions, clé SSH de l'utilisateur), après accord de l'utilisateur pour la mise en ligne. Ordre : lancer le script Grist d'abord si le widget dépend de nouvelles colonnes, puis pousser.

## Livraison

1. Écrire le fichier au nom stable convenu, **directement dans le dossier grist-scripts** du Mac.
2. Le lancer via Remote Control et rendre compte du rapport (`[créé]`, `[mis à jour]`…) en quelques lignes.
3. Seulement si Remote Control ou l'accès dossier est indisponible : donner la commande prête à coller (sans clé, lue dans `~/.grist_key`), et au besoin le fichier complet.
