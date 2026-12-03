# SC_Prospects : import de SC_WaalaxyExport, puis suppression de la table

Version : 1.0.0
Date : 2026-12-03 (S261117z-ccdd, accord de David : « Importer puis supprimer », puis « Oui, supprime-la »)

## I- Résultat

-> `SC_Prospects` (`m163jpgx02zhgnc`) : 75 fiches avant, 617 après (542 ajoutées, 36 complétées).

-> `SC_WaalaxyExport` (`mdsxq0fdmdxujvz`, 578 lignes) : supprimée de NocoDB.

-> Contrôle avant suppression : 578 lignes sur 578 retrouvées par `WaalaxyLeadId`, 0 écart sur les 5 champs copiés, champs d'origine des anciennes fiches inchangés.

## II- Champs ajoutés à SC_Prospects

| Champ | Type | Origine |
|---|---|---|
| `LinkedInURL` | URL | `ProfileURL` |
| `StatutWaalaxy` | texte | `OutreachStatus` : sourced 458, inviteSent 85, inviteAccepted 5, messaged 25, hasReplied 3, notInterested 2 |
| `WaalaxyLeadId` | texte | clé de rapprochement |
| `Headline` | texte long | `Headline` (« -- » laissé vide) |
| `Region` | texte | `Region` |

`QualificationStatus` n'est pas repris : il valait `qualified` sur les 578 lignes.

## III- Fiches ajoutées

`Statut` = Nouveau, `Source` = LinkedIn, `SourceCode` = `WAALAXY_IMPORT`, `DateEntree` = 2026-12-03.

La vue « Pas encore appeles » a reçu le filtre `SourceCode` différent de `WAALAXY_IMPORT` : elle montre les mêmes 75 fiches qu'avant l'import.

## IV- Doublons repérés

Cinq personnes ont deux fiches (une du 30/11 avec les notes Waalaxy, une du 02/12 en `WAALOS_RECOVERY`) : 9/70, 10/71, 30/73, 31/74, 41/75. Les champs Waalaxy sont portés par la fiche du 30/11. Aucune fiche fusionnée ni supprimée.

## V- Retour arrière

Export complet de la table supprimée : `C:/DR/DR_Professionnel/Pr_SalesCloser/SC_Outils/SCOt_Prospection/261203_SCOtPn_Export-SC_WaalaxyExport_v1.json` (hors dépôt : données personnelles). Les 542 fiches ajoutées se retrouvent par `SourceCode` = `WAALAXY_IMPORT`.
