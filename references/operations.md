---
document:
  status: DRAFT
  role: DERIVED
  provenance: Matrice M1, contrat fournisseur et recettes du paquet.
---

# Opérations Jira

Un droit M3 associe le reçu approuvé, l’opération, la ressource **exacte** et la connexion. Le propriétaire fixe les valeurs de chaque paramètre fourni avec `parameterValues`. Utiliser les exemples de formes et de requêtes dans [recette.json](../tests/recette.json), le contrat OpenAPI et [le manifeste](../kiao-broker.json). Les recettes rejouent des requêtes historiques déclarées avec des données locales. Les champs publics sont la projection commune retenue. Chaque candidat illustre des variantes bornées d’usages historiques. Les filtres, formats et champs supplémentaires demandent une révision et une recette dédiées.

Accorder séparément le projet et chaque ticket. Les JQL de recette sont des filtres complets de projet inscrits dans le droit. Les recherches à jeton refusent une réponse incomplète. Les vues de ticket exposent des champs fixés au contrat. Pour les commentaires, inscrire le corps et l’audience exacts dans le droit.

| Opération | Usage M1 | Méthode |
| --- | --- | --- |
| `jira.issue.get` | `issue get` | GET |
| `jira.issue.details` | `issue get --fields <champs métier approuvés>` | GET |
| `jira.issue.search` | `issue search` | POST |
| `jira.issue.create` | `issue create` | POST |
| `jira.issue.edit` | `issue edit` | PUT |
| `jira.issue.transitions` | `issue transitions` | GET |
| `jira.issue.edit_field` | `issue edit-field` | GET |
| `jira.issue.link_types` | `issue link-types` | GET |
| `jira.comment.get` | `comment get` | GET |
| `jira.comment.create` | `comment create` | POST |
| `jira.comment.edit` | `comment edit` | PUT |
| `jira.project.get` | `project get` | GET |
| `jira.project.list` | `project list` | GET |
| `jira.project.types` | `project types` | GET |
| `jira.project.create_fields` | `project create-fields` | GET |
| `jira.project.components` | `project components` | GET |
| `jira.project.versions` | `project versions` | GET |
| `jira.field.search` | `field search` | GET |
| `jira.user.me` | `user me` | GET |
| `jira.user.search` | `user search` | GET |
| `jira.filter.get` | `filter get` | GET |
| `jira.board.get` | `board get` | GET |
| `jira.board.issues` | `board issues` | GET |
| `jira.board.backlog` | `board backlog` | GET |
| `jira.sprint.issues` | `sprint issues` | GET |
| `jira.sprint.list` | `sprint list` | GET |
| `jira.sprint.get` | `sprint get` | GET |
| `jira.sprint.create` | `sprint create` | POST |
| `jira.sprint.edit` | `sprint edit` | POST |
| `jira.worklog.get` | `worklog get` | GET |
| `jira.worklog.add` | `worklog add` | POST |
| `jira.attachment.list` | `attachment list` | GET |
| `jira.request.comment.create` | `commentaire de demande Service Management, public ou interne` | POST |

## Usages M1 en attente

| Opération attendue | Dépendance |
| --- | --- |
| `jira.issue.assign` | Le fournisseur confirme la mutation sans corps JSON. M3 renverrait un échec après la mutation. |
| `jira.issue.transition` | Le fournisseur confirme la mutation sans corps JSON. M3 renverrait un échec après la mutation. |
| `jira.issue.link` | Le fournisseur confirme la mutation sans corps JSON. M3 renverrait un échec après la mutation. |
| `jira.watcher.add` | Le fournisseur confirme la mutation sans corps JSON. M3 renverrait un échec après la mutation. |
| `jira.sprint.move` | Le fournisseur confirme la mutation sans corps JSON. M3 renverrait un échec après la mutation. |
| `jira.sprint.backlog` | Le fournisseur confirme la mutation sans corps JSON. M3 renverrait un échec après la mutation. |
| `jira.attachment.upload` | M3 émet des corps JSON. Jira demande multipart/form-data et X-Atlassian-Token. |
| `jira.attachment.download` | M3 exige une réponse JSON et interdit les redirections. Le téléchargement exige un droit sur la pièce et son ticket. |
| `jira.comment.list` | Les métadonnées du fournisseur exigent un calcul ou un jeton distinct d’un lien HTTPS absolu de M3. |
| `jira.worklog.list` | Les métadonnées du fournisseur exigent un calcul ou un jeton distinct d’un lien HTTPS absolu de M3. |
| `jira.issue.changelog` | Les métadonnées du fournisseur exigent un calcul ou un jeton distinct d’un lien HTTPS absolu de M3. |
| `jira.issue.description` | Le DAF Jira complet exige une projection sûre des nœuds et attributs imbriqués, y compris les liens. |
| `jira.issue.links` | M3 ne peut vérifier à la fois le ticket entrant et le ticket sortant pour chaque lien. |
| `jira.filter.list` | Cette collection de site peut mêler des filtres de projets différents. M3 ne calcule pas leur périmètre JQL. |
| `jira.board.list` | Un filtre de liste peut cibler le projet mais la réponse ne prouve pas le rattachement de chaque board. |
| `jira.priority.search` | Le périmètre projet est exprimé par des associations de schémas de priorité, qui exigent un contrôle métier. |

[API fournisseur](https://developer.atlassian.com/cloud/jira/platform/rest/v3/)

## Vérifier le dépôt

Depuis un clone de ce dépôt, exécuter `tests/verify.sh REPERTOIRE_WORKER_M3`.
Le worker de référence est au commit `4c88a6b734891711633d38757a6f0a1493079eaa`.
La recette HTTPS rejoue l’ancienne requête déclarée, puis vérifie le client et le vrai courtier sur un socket Unix. Pour exécuter aussi les exemples dans une carte AI Codex et une carte System Script, fournir l’image M3 par digest dans `KIAO_TEST_BROKER_IMAGE`.
L’inférence Codex utilise un témoin local.

Pour vérifier l’installation indépendante dans Codex et Claude, exécuter `tests/verify-apm.sh "$(pwd)" "$(command -v apm)"` avec APM 0.39.1.
