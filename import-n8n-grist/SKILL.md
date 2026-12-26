---
name: import-n8n-grist
description: Importer un fichier CSV/Excel en lot dans des tables Grist via un flux n8n (résolution d'identité, dédoublonnage, écriture par paquets).
---

# Import en lot CSV/Excel → Grist via n8n — méthode

Méthode éprouvée pour charger un fichier (ex. export RH enseignants) dans des tables Grist, avec résolution/dédoublonnage des lignes et rapport de création. Le « flux n°2 » sert de patron pour tous les imports en lot.

## Règle d'or : écriture n8n → Grist
- Seul mode **fiable** : nœud HTTP en **Raw body + Content-Type `application/json` + `JSON.stringify(...)`**.
- Les modes « Using JSON » et « Using Fields Below » échouent (`records is missing/not an array`).

## Lecture du fichier — pièges constants
1. **BOM Excel** : Excel colle parfois un caractère invisible en tête → le 1er nom de colonne devient `\uFEFFNom` et `row.Nom` ressort vide (toutes les lignes partent en « non trouvées »). Nettoyer les clés en tête :
   `k.replace(/^[\uFEFF\u200B\xA0\s]+/,'').trim()`.
2. **Intitulés de colonnes** : ils doivent correspondre **exactement** à ce qu'attend le code. Prévoir un helper de lecture tolérante (`pick`) pour les intitulés variables.
3. **CSV = format de référence** (plus sûr que l'Excel pour l'import).

## Clé d'identité (dédoublonnage)
- Clé **stable** = `flat(Nom)|flat(Prenom)|date(naissance)`.
- Le **mail n'entre JAMAIS dans la clé** (sinon doublons quand on ajoute le mail d'un agent). Le mail est une donnée, pas un identifiant.
- Un changement de logique de clé impose un dernier reset : vider les tables cibles puis réimporter.

## Normalisation des mails (export RH)
- Peuvent contenir majuscules et espaces parasites (ex. espace final).
- À l'écriture : `low(getMail(r)).replace(/\s+/g,'')` ; lecture via un helper `getMail`/`pick`.

## Performances / limites Grist
- Nœuds **HTTP GET de référentiels** (lus une seule fois) : activer **Settings → Execute Once**, sinon ils tournent une fois par ligne → erreur **429 Too many requests**.
- Grist limite chaque requête d'écriture à **1 Mo** → pour de gros lots, découper le POST en **paquets d'environ 100 records** (le nœud POST s'exécute une fois par item).

## Listes de choix renvoyées par l'API
- Forme `["L", ...valeurs]` → helper `gval` pour masquer le marqueur `"L"`.

## Fin d'affectation / données historiques
- Ne jamais **supprimer** une ligne devenue inactive : PATCH `Active=false`. L'historique est utile.

## Trame du flux (patron « flux n°2 »)
1. Déclencheur + lecture du fichier (nettoyage BOM + helpers d'intitulés).
2. GET des référentiels nécessaires (**Execute Once**).
3. Pour chaque ligne : construire la clé d'identité, chercher si elle existe.
4. Créer (POST) ou mettre à jour (PATCH) ; accumuler un **rapport de création** (créés / mis à jour / non résolus).
5. Écriture par paquets d'environ 100 records.
6. Restituer le rapport (lignes non résolues = à vérifier, souvent un intitulé de colonne).

## RGPD
Données nominatives (enseignants, élèves) : le traitement reste dans l'écosystème souverain (n8n + Grist apps.education.fr). Ne pas faire transiter ces fichiers par une IA non conventionnée.
