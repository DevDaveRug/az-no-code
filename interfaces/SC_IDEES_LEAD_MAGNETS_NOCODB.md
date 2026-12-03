# Banque d'idées lead magnets et commentaires du pod dans NocoDB

Version : 0.1.0
Date : 2026-12-02

## 1- Ce qui a changé

La banque d'idées de lead magnets et le suivi des commentaires du pod SOLO AI MACHINE Boost vivaient dans Notion. Ils sont copiés dans NocoDB, base « Sales Closer Souverain » (`phwalskbrftv4o4`), à la demande de David (UQ du 02/12 : « Banque et pod »). La base reste privée : seuls David, LIA'M et Claude y accèdent.

Notion n'a pas été modifié ni supprimé. La copie est un instantané du 02/12. Tant que les skills n'ont pas été repointés vers NocoDB, ils écrivent encore dans Notion.

## 2- Les deux tables

| Table | Identifiant | Lignes | Vues |
|---|---|---|---|
| `SC_IdeesLeadMagnets` | `meubsub1mteom2j` | 21 | « Pipeline » (Kanban par Statut), « A publier » (Validé, Post rédigé, Visuel prêt, Programmé, triées par DatePrevue) |
| `SC_CommentairesPodSAM` | `mzts0u83oq81ier` | 19 | « A commenter » (À commenter, Commentaire prêt), « Par date » (la plus récente en premier) |

### SC_IdeesLeadMagnets (source Notion : « Banque d'idées lead magnets »)

| Champ NocoDB | Champ Notion | Type |
|---|---|---|
| Sujet (titre) | Sujet | texte |
| Statut | Statut | choix : Proposé, Validé, Post rédigé, Ressource créée, Visuel prêt, Programmé, Publié, Écartée |
| Angle | Angle | choix (11 valeurs) |
| Declencheur | Déclencheur | choix (6 valeurs) |
| TypeRessource | Type de ressource | choix (9 valeurs) |
| SourceIdee | Source de l'idée | choix : Actualité, Conversation, Format, Preuve de David |
| Cible, MotCle, HeurePubliee | Cible, Mot-clé, Heure publiée | texte |
| AnglePromesse, PourquoiMaintenant, PostLinkedIn, ALT | Angle / Promesse, Pourquoi maintenant, Post LinkedIn, ALT | texte long |
| DatePrevue | Date prévue | date |
| SourceActu, Ressource, Reference | Source actu, Ressource, Référence | lien |
| ScoreReference, ImpressionsJ7, CommentairesObtenus | Score référence, Impressions J+7, Commentaires obtenus | nombre |
| Visuel | Visuel | pièce jointe (vide : aucune ligne n'en portait) |
| NotionId | identifiant de la page Notion | clé de la ligne copiée |

### SC_CommentairesPodSAM (source Notion : « Commentaires du pod SAM »)

| Champ NocoDB | Champ Notion | Type |
|---|---|---|
| Post (titre) | Post (auteur et sujet) | texte |
| Statut | Statut | choix : À commenter, Commentaire prêt, Posté |
| Mode, Pod, TypePost, Reciprocite | Mode, Pod, Type de post, Réciprocité | choix |
| Auteur, HeurePostee, MotCle | Auteur, Heure postée, Mot-clé | texte |
| LienPost | Lien du post | lien |
| Date | Date | date |
| TextePost, NotreCommentaire, ThemePost, PistesProposees, MessagePod, CeQuiAMarche, ReponseAuteur | Texte du post, Notre commentaire, Thème du post, Pistes proposées, Message envoyé au pod, Ce qui a marché ou non, Réponse de l'auteur | texte long |
| Commentaires30min, Commentaires2h | Commentaires reçus à +30 min, à +2 h | nombre |
| VisiteOuInvitation | Visite ou invitation reçue | case |
| ImageDansNotion | (nouveau) | case cochée sur les 3 lignes dont l'image reste dans Notion |
| ImagePost | Image du post | pièce jointe (vide) |
| NotionId | identifiant de la page Notion | clé de la ligne copiée |

Les 3 images du pod restent dans Notion : leurs liens de fichier expirent, la copie ne les emporte pas.

## 3- Contrôles faits le 02/12

-> Comptes par statut identiques à Notion (banque : 9 Validé, 5 Proposé, 2 Programmé, 2 Visuel prêt, 1 Post rédigé, 1 Publié, 1 Écartée ; pod : 19 Posté).

-> Pour chaque ligne, longueur en caractères de tous les champs texte et nombre d'espaces insécables comparés à Notion : 40 lignes sur 40 identiques.

-> Aucun caractère corrompu relu dans NocoDB.

## 4- Écrire et relire (skills, tâche planifiée du 15, fiches de publication)

-> Adresse : `https://sb-nocodb.coolify.salescloser.fr`, en-tête `xc-token`, clé `NOCODB_API_TOKEN` du fichier de secrets local (jamais affichée, fichier jamais sourcé).

-> Ajouter : `POST /api/v2/tables/<id>/records` avec une liste de lignes. Modifier : `PATCH /api/v2/tables/<id>/records` avec `Id`. Lire : `GET /api/v2/tables/<id>/records?viewId=<vue>`.

-> Les accents partent en JSON depuis un script Node. Un argument `curl` sous Git Bash remplace « é » par un caractère corrompu.

-> `NotionId` sert à ne pas dupliquer : relancer la copie ajoute seulement les lignes dont l'identifiant manque.

## 5- Retour arrière

Aucune écriture dans Notion. Pour défaire la copie, supprimer les deux tables dans NocoDB (menu de la table, « Supprimer »), ou par l'API :

```
DELETE /api/v2/meta/tables/meubsub1mteom2j
DELETE /api/v2/meta/tables/mzts0u83oq81ier
```

## 6- Reste à faire

-> La session d repointe ses skills (`idee-lead-magnet-post-maker`, `commente-pod-sam`, `rep-commentaires`), la tâche planifiée « lead-magnets-mensuels-theme-et-production » du 15 et les fiches de publication.

-> Après la bascule, plus aucune écriture dans Notion.

## Mise à jour du 2026-12-03 (S261117z-ccdd)

-> Colonne `ImageNC` (URL) dans `SC_IdeesLeadMagnets` : lien qui ouvre l'image dans NextCloud Files, donné par `node scripts/nocodb-contenu.mjs lien-image <fichier.png>` (dépôt dr-context). La colonne `Visuel` existe encore mais reste vide : aucune pièce jointe (choix de David, 15 images détachées, dr-context#2000, ajouté par la session d).

-> Colonne `ICP` (choix unique) : cible de l'idée. Valeur actuelle « Cabinets de conseil et organismes de formation », à remplir sur chaque nouvelle ligne ; une autre cible aura sa valeur et sa Fiche ICP dans dr-context (`PrFoIACsDjErMc_ICP-<Cible>/`).

-> Colonne `IdGhostLemon` et vue « Programmés » : ajoutées le 02/12.

-> Écriture : `scripts/nocodb-contenu.mjs` (dr-context). Les bases Notion d'origine sont à la corbeille Notion depuis le 03/12 ; les 3 images du pod n'ont pas été reprises (choix de David), les posts restent accessibles par `LienPost`.
