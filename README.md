# gene-skills

Bibliothèque de *skills* réutilisables (méthodes de travail versionnées).

Source de vérité des skills : ce dépôt. Pour **activer** un skill dans Claude, il faut l'installer côté compte/organisation Claude (le stockage ici ne suffit pas à l'activer).

## Convention
- un dossier par skill, nommé en minuscules-avec-tirets ;
- chaque dossier contient un `SKILL.md` (en-tête `name` + `description`, puis la méthode) ;
- scripts et annexes réutilisables dans un sous-dossier `scripts/`.

La `description` de chaque `SKILL.md` est la phrase qui déclenche le chargement automatique du skill : la soigner.

## Skills disponibles
| Skill | À quoi il sert |
|---|---|
| `widget-grist` | Construire/modifier un widget personnalisé Grist (HTML/JS, Forge, grist-plugin-api). |
| `import-n8n-grist` | Importer un CSV/Excel en lot dans Grist via n8n (identité, dédoublonnage, écriture par paquets). |
| `script-grist-terminal` | Produire un script de configuration Grist idempotent, à nom stable, clé API jamais dans le fichier. |
