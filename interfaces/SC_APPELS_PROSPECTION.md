# Appels de prospection dans le CRM souverain (NocoDB)

Créé le 29/11/2026. Base NocoDB « Sales Closer Souverain » (`phwalskbrftv4o4`), choix de David. Demande portée par la session `ccdd-t-s261127`. La version Airtable et la version Code ne sont pas concernées.

## Principe

Une seule table de personnes et d'organismes, `SC_Prospects`. `SC_Appels` porte une ligne par appel, reliée au prospect. L'organisme, le numéro appelé et l'adresse e-mail ne sont pas recopiés dans `SC_Appels`.

Une fiche prospect n'est créée que pour un organisme réellement appelé. Aucune donnée réelle n'a été importée à la création de la structure. Le tableur des organismes du partenaire n'est pas à diffuser.

## `SC_Prospects` (`m163jpgx02zhgnc`) : ce qui a changé

| Champ | Type | Id | Valeurs |
|---|---|---|---|
| Provenance | Sélection unique | `cwbrusvrx6rr3h0` | Lucilane, Lead magnet, Autre |
| Cible | Sélection unique | `cddar16nka1yscq` | Organisme de formation, Expert-comptable, Société de paie, Autre |
| Source | Sélection unique (existant) | `czi11gz2u8crrle` | LinkedIn, Recommandation, Site, Autre, Tableur partenaire, Base externe |
| Appels | Lien vers `SC_Appels` | `cm8c923zd74dk37` | |
| NbAppels | Rollup (nombre d'appels) | `ctagkucckekp4xf` | |
| Action | Sélection unique (existant) | `cbhn2i3z597g89w` | Relancer, Repondre, Rien a faire (les choix manquaient, ajoutés le 29/11) |

## `SC_Appels` (`mz07xyoq4m3wju0`)

| Colonne du bilan d'appels | Champ NocoDB | Type |
|---|---|---|
| (à composer : date et heure) | Appel (titre de la ligne) | Texte |
| conversation_id (clé, à vérifier avant tout ajout) | ConversationId | Texte |
| a_faire | AFaire | Texte (la valeur du bilan est une phrase libre) |
| date | DateAppel | Date `AAAA-MM-JJ` |
| heure | Heure | Texte |
| duree_s | DureeSecondes | Nombre |
| fin | Fin | Texte |
| email_parti | EmailParti | Case à cocher |
| interlocuteur | Interlocuteur | Texte |
| accepte_robot | AccepteRobot | Texte |
| creneau | Creneau | Texte |
| accord_email | AccordEmail | Case à cocher |
| siren_valide | SirenValide | Texte |
| nda_valide | NdaValide | Texte |
| heures_par_semaine | HeuresParSemaine | Texte |
| clause_confidentialite | ClauseConfidentialite | Texte |
| condition_pour_oui | ConditionPourOui | Texte long |
| opposition | Opposition | Case à cocher |
| derniere_etape | DerniereEtape | Texte |
| rappel | Rappel | Texte |
| moment_rappel | MomentRappel | Texte |
| refus_ia | RefusIA | Texte |
| motif_arret | MotifArret | Texte long |
| cout_usd | CoutUSD | Décimal |
| version_script | VersionScript | Texte |
| (lien) | Prospect | Lien vers `SC_Prospects`, id `cbqlp83bbj9n7za` |

Colonnes du bilan portées par la fiche prospect : `organisme` vers `Entreprise`, `numero_appele` vers `Telephone`, `adresse_email` vers `Email`.

## Vues

| Table | Vue | Id | Contenu |
|---|---|---|---|
| SC_Prospects | Lucilane | `vwnqqrx449qc1lj1` | Provenance = Lucilane |
| SC_Prospects | Pas encore appeles | `vwz7dp3lgf0rgq47` | NbAppels = 0 (inclut les prospects hors prospection) |
| SC_Prospects | OF hors Lucilane a appeler | `vw4zwikpd36mpiuf` | Cible = Organisme de formation, Provenance différente de Lucilane (ou vide), NbAppels = 0 |
| SC_Appels | A traiter | `vwno3ekue9x7ea5d` | AFaire rempli, tri par date décroissante |

## Écrire par l'API

En-tête `xc-token` (variable `NOCODB_API_TOKEN`). Envoyer le texte accentué en JSON depuis un script (Node), pas en argument `curl` sous Git Bash : l'accent s'abîme.

```
POST /api/v2/tables/mz07xyoq4m3wju0/records
POST /api/v2/tables/mz07xyoq4m3wju0/links/cbqlp83bbj9n7za/records/<idAppel>   corps : [{"Id": <idProspect>}]
```

## Essai du 29/11

Un prospect et un appel fictifs ont été créés, reliés, puis supprimés. Constaté : `NbAppels` passe à 1, le prospect sort de « Pas encore appeles », l'appel paraît dans « A traiter ». Comptes revenus à 8 prospects et 0 appel. Vue « OF hors Lucilane a appeler » essayée avec 4 fiches fictives, supprimées : seuls l'organisme sans provenance et celui venu d'un lead magnet y paraissent.

## Accès

Trois accès seulement : David, LIA'M (qui passe les appels) et Claude. Aucun partage ni membre externe n'est prévu. « Lucilane » désigne l'origine d'une fiche (les listes Lucilane) et le service où les organismes de formation sont invités à s'inscrire.

Pour trouver les organismes à appeler en dehors des listes Lucilane : vue « OF hors Lucilane a appeler ».

## Retour arrière

Dans l'ordre : `DELETE /api/v2/meta/views/<id>` (4 vues), `DELETE /api/v2/meta/columns/<id>` pour `NbAppels`, `Appels`, `Provenance`, `Cible`, puis `DELETE /api/v2/meta/tables/mz07xyoq4m3wju0`. Les deux choix ajoutés à `Source` et les trois d'`Action` se retirent dans l'éditeur du champ.
