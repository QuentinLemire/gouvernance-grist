# Arrivées-Départs MOM

- **Document** : https://grist.numerique.gouv.fr/o/arrivees-departsmom/7vFZ964YgDgJ/ArriveesdepartsMOM
- **Rôle** : fiches d'arrivée et de départ des agents (DGOM, SMA, CABMOM), circuit RH → bureau → BSSIOM, annuaire.
- **Dernier audit** : 2026-11-23 — **conforme : 17 points sur 17** (`scripts/auditer-norme.js`), nommage strict compris.

## État par principe (audit automatique du 2026-11-23)

| Principe | État | Détail |
|---|---|---|
| P1 Territoires, Parametres, Accueil, Support, Support_commentaires, Journal_Admin, Documentation | ✅ | Installés ; Documentation remplie (nouveauté, 3 guides, FAQ, procédure administrateur) |
| P1 Entites | ✅ | Colonnes de la norme + colonnes propres : `libelle`, `emetteur`, `utilise`, `etape_bureau` |
| P1 Utilisateurs | ✅ | Colonnes de la norme (`Entite` + `Perimetre`, `Entites_vues`, `Actif`…) + colonnes propres : `qualite`, `est_moi`, `utilise`, `bureaux`, `par_bureau` |
| P2 Traçabilité | ✅ | Les 17 tables métier |
| P3 Nommage | ✅ | Toutes les colonnes en majuscule initiale (≈ 190 renommées le 2026-11-23) ; `Courriel`, `Courriel_cle`, `Courriel_pro` |
| P4 Ordre des colonnes | ✅ | Traçabilité en dernier |
| P5 Droits | ✅ | `user.Profil` ; rôles génériques + rôles métier (ci-dessous) ; non-inscrits, inactifs ou sans rôle : Accueil seulement ; 133 règles (245 avant simplification du 2026-11-23) |
| P6 Registre unique | ✅ | Agents partis dans `Personnel` (colonne `parti`) |
| P7 Widgets | ✅ | Accueil, Documentation, Support, Administration chargés depuis le dépôt (Boîte à outils, hors socle, non installée) ; fiches (4 pages) et pilotage (3 pages) collés dans le document, un code chacun, copie versionnée localement |
| Formules en erreur | ✅ | Aucune |

## Menu
Accueil (Documentation, Support) · Fiche d'arrivée · Fiche de départ · Bannette du bureau · Pilotage (Personnel présent, Personnel parti, Fiches des agents partis, Annuaire) · Administration (Utilisateurs, Référentiel, Données des agents).
« Ranger le menu » garde Référentiel et Données des agents sous Administration (pages métier déjà rangées sous Administration : elles y restent depuis le 2026-11-23).
Les pages de la norme sont liées à un commit du dépôt : Administration → Structure → « Mettre les pages à la dernière version ».
Les pages d'administration portent un « Verrou administration » (section sur la table `VueAdmin`, illisible hors administrateurs) : elles n'apparaissent pas aux autres rôles.

## Vérifié « en tant que » (2026-11-23)
- Gestionnaire SMA : menu sans Administration ; Personnel présent = les 3 agents du SMA.
- Chef du bureau BCL : Personnel présent = le seul agent du BCL.
- Personne non inscrite : seulement l'Accueil, avec l'écran « Demander un accès ».
- BSSIOM : les 13 agents présents, menu sans Administration ; coche et décoche les applications ouvertes sur une fiche signée, refusé sur une fiche non signée.

## Simplification des règles d'accès (2026-11-23)
- 245 règles → **133** (53 → 45 ressources), droits vérifiés identiques pour le gestionnaire SMA, le chef du bureau BCL et le BSSIOM.
- Sauvegarde des anciennes règles : `sauvegardes/regles_acl_2026-11-23_avant_simplification.json` (copie locale des widgets).
- Retiré des groupes de colonnes : `+U` administrateur, `-U` hors entité et `-U` final (répétés partout, déjà couverts par les règles de table et par défaut) ; condition d'entité intégrée à chaque `+U` restant.
- Règles de table : « hors entité » et « hors bureau » fusionnés en une seule règle `-RUD` et une seule `-CU`.
- Règles par défaut : « non inscrit », « inactif » et « sans rôle » en une seule règle.
- Défaut corrigé au passage : la règle du BSSIOM sur les applications ouvertes utilisait `rec.agent.arrivee_signee` (suivre une référence), que Grist n'évalue pas : le BSSIOM ne pouvait pas cocher. Remplacée par `rec.verrou` (vrai dès que l'arrivée est signée).

## Plan de mise à la norme

### Phase A — ajouts sans incidence (faite le 2026-11-23)
- Installateur de la norme lancé pour `referentiel_territoires`, `parametres`, `accueil_public` seulement (cette combinaison ne pose aucune règle d'accès).
- Traçabilité ajoutée aux 14 tables métier ; pages Territoires, Paramètres, Accueil rangées sous Administration.

### Phase B — Entites et Utilisateurs (faite le 2026-11-23)
Décision du 2026-11-23 : Entité + Périmètre.
- `email`, `nom`, `role`, `entites_vues` renommées `Email`, `Nom`, `Role`, `Entites_vues` ; `Entites.code` → `Nom` (Grist a mis à jour formules et règles) ;
- `entites` (liste) remplacée par `Entite` (principale) + `Perimetre` (les autres ; le BSSIOM : toutes) — droits calculés identiques pour chaque utilisateur ;
- rôle « Admin » → « Administrateur » ; « Contributeur » ajouté ; attribut `user.Moi` → `user.Profil` (lookup sur `Email_cle`, 161 règles réécrites) ;
- Support, Support_commentaires, Journal_Admin, Documentation installés, avec leurs règles (confidentialité du support, journal réservé, documentation en lecture) ;
- pages standard créées (widgets du dépôt), anciennes pages d'administration retirées du menu.
- **Reste pour plus tard** : la table `Bureaux` reste une table métier (11 colonnes Référence, 24 règles) ; la passer en sous-entités de `Entites` est une étape à part.

### Phase C — nommage (P3) (faite le 2026-11-23)
- ≈ 190 colonnes renommées (`nom` → `Nom`, `email_pro` → `Courriel_pro`, `Email` → `Courriel`…) par `RenameColumn` : Grist a mis à jour formules et règles d'accès.
- **À reprendre à la main** : les formules qui lisent une autre ligne (`$group[0].nom` dans l'annuaire, `p = …; p.statut`) — 20 formules corrigées ; le code des fiches et du pilotage (script `migration/renommer_code.py` de la copie locale, exceptions : classes CSS, identifiants d'éléments, état des filtres, fichiers de l'export Excel).
- Vérifié : aucune formule en erreur, 7 widgets à jour, circuit complet (RH → chef de bureau → BSSIOM → « Installé ») rejoué avec un agent de test, droits par rôle inchangés.
- ⚠️ Les flux n8n qui lisent l'annuaire (`Personnel_summary_Cle`) par l'API doivent utiliser les nouveaux noms (`Nom`, `Prenom`, `Courriel`, `Telephone`…).
- Corrigés au passage : la Bannette ne se chargeait pas (aucune lecture au démarrage) et y affichait des fiches déjà signées (une section non lue effaçait la signature connue de Personnel).

## Données source (2026-11-24)
Inventaire table par table et colonne par colonne (formules, règles d'accès, code des widgets, pages de la norme) : tout sert, sauf le module **Territoires** (table et colonne `Entites.Territoire`, vides et inutilisées), retiré. Le document compte 22 tables ; audit 15/15 (le module retiré n'est plus contrôlé).
Restent à trancher plus tard : `Bureaux.Rattachement` (sous-direction du bureau, inutilisée mais informative) ; `Personnel.Cree_le` / `Cree_par`, doublons de la traçabilité de la norme encore lus par les fiches et une règle d'accès.

## Identifiant de l'agent et doublons (2026-11-24)
- `Personnel.Identifiant` : le RIO (sans espaces, en majuscules), sinon « NOM Prénom ». Repris dans l'annuaire (`Personnel_summary_Cle.Identifiant`, utile pour n8n).
- `Personnel.Doublon_identifiant` : vrai si un autre agent **présent** est la même personne — même RIO quand les deux en ont un, sinon même nom et prénom (accents et majuscules ignorés). Les agents partis ne comptent pas : un agent qui revient a une nouvelle fiche, l'ancienne reste dans l'historique.
- Tant qu'il y a doublon, la fiche affiche une alerte et ne peut être ni transmise au bureau ni signée (règles d'accès ; administrateurs et propriétaires exemptés pour corriger).
- Clé `Cle` supprimée le 2026-11-24 : chaque section pointe directement vers sa ligne de Personnel (colonne `Agent`, référence saisie). La fiche crée l'agent, puis ses sections. `Doublon` (sections) se calcule désormais sur `Agent` et empêche une 2e ligne de section pour le même agent ; `Cle_ok` a disparu.
- Annuaire : vue de Personnel filtrée sur `Present` (colonnes `Telephone`, `Situation`, `Present` calculées dans Personnel) ; l'ancienne table de résumé `Personnel_summary_Cle` est supprimée — **les flux n8n lisent désormais la table `Personnel` (filtre `Present`)**.
- Grade : saisie libre, avec en suggestion les grades déjà renseignés (plus de liste figée dans le code).

## Tables de la gouvernance (2026-11-24)
Renommées `Gouv_…` (🧱 socle, 🧩 modules) ; les tables métier et le référentiel gardent leur nom. ⚠️ Les flux n8n qui lisaient `Utilisateurs` lisent désormais `Gouv_Utilisateurs`.

## Deux tables de fiche : `Arrivee` et `Depart` (2026-11-24)
- Les huit tables de section (`Arrivee_Poste`, `_Telephonie`, `_Informatique`, `_Listes`, `_Signature`, `Depart_Materiel`, `_Comptes`, `_Signature`) sont fusionnées en **`Arrivee`** (56 colonnes) et **`Depart`** (37 colonnes), une ligne par agent reliée par `Agent`. Colonnes rangées dans l'ordre du formulaire papier.
- Deux verrous par table : `Verrou` (contenu de la fiche, figé à la signature) et `Verrou_signature` (case de signature, reste modifiable pour retirer la signature).
- Règles d'accès reprises à l'identique (groupes de colonnes) ; la règle de création interdit toujours de pré-remplir la fiche. La ligne `Depart` n'est créable qu'une fois l'arrivée signée.
- Formules adaptées : `Personnel.Telephone`, `Personnel.Maj_sections`, `Listes.Utilise`, `Boites.Utilise`.
- Testé rôle par rôle (lecture, saisie, signature, création de départ, refus hors entité/bureau) : conforme.
- ⚠️ Flux n8n : lire `Arrivee` / `Depart` au lieu des anciennes tables de section.

## Partage RH / chef de bureau à la DGOM (2026-11-24)
- RH : identité, grade, date du mouvement, date de fin de contrat, statut, bureau, poste et équipements, observations.
- Chef de bureau (ou adjoint) : fonction, pièce, téléphonie, accès internet, réseau local, applications, messagerie, **listes de diffusion et accès aux boîtes partagées** (passés de la RH au chef de bureau), puis signature. SMA et CABMOM (« RH seul ») : la RH remplit tout.
- Affichage : tant que la fiche n'est pas signée, chacun ne voit que sa partie (la RH la sienne, le chef de bureau la sienne) ; la partie de l'autre est remplacée par un encadré. Identité, affectation, signature et observations restent visibles de tous. Fiche entière une fois signée, pour les administrateurs, et à l'étape « RH seul ». C'est un confort d'affichage, pas une protection : les données restent lisibles selon les règles d'accès.
- La RH peut corriger sa partie jusqu'à la signature, même après la transmission au bureau (droits et fiche).
- « Transmettre au bureau » reste grisé tant que la partie RH est incomplète : nom, prénom, grade, date du mouvement, statut (et sa précision si « Autre »), date de fin de contrat pour un contractuel, vacataire, stagiaire ou apprenti, bureau. La fiche affiche ce qui manque.

## Menus par rôle (2026-11-24)
- **Pilotage** (avec, dessous, Fiche d'arrivée, Fiche de départ, Personnel présent, Personnel parti, Fiches des agents partis) : réservé aux gestionnaires RH (BRC), au BSSIOM et aux administrateurs. Verrou : section repliée « Verrou pilotage » sur la table `VuePilotage`, réglée dans le panneau des droits comme `VueAdmin`.
- Le **chef et l'adjoint du BRC** voient aussi le Pilotage : règle ajoutée sur `VuePilotage` avant le refus des chefs (`1 in user.Profil.Bureaux`, le BRC étant le bureau n° 1 du référentiel). Ils voient aussi **tous les agents de la DGOM** (`Gouv_Utilisateurs.Par_bureau` est faux pour qui a le bureau BRC), mais ne remplissent et ne signent que les fiches des agents du BRC.
- **Administration** : administrateurs et BSSIOM (lecture de `VueAdmin` ouverte au rôle BSSIOM).
- **👥 Agents de mon bureau** (nouvelle page, pour tous) : liste des agents non partis que l'on peut voir (le chef : ceux de son bureau) et leur fiche, au choix arrivée ou départ ; le chef y signe les départs. Widget fiche en mode `BUR`.
- **Annuaire** : sous le Pilotage, même verrou (RH, BSSIOM, administrateurs) ; les bureaux n'ont besoin que de leurs agents (page « Agents de mon bureau »).
- **Bannette du BSSIOM** : le rôle BSSIOM y trouve les arrivées signées pas encore « Installé » (« Accès à ouvrir ») et y coche chaque accès ; la fiche quitte la bannette quand tout est ouvert. La liste « À compléter et signer » est réservée aux chefs de bureau (et administrateurs).
- **Volet « Hors fiche papier » supprimé** (trop complexe) : plus de scans joints depuis la fiche ni de lignes « créée par » ; les cases du BSSIOM sont dans sa bannette, qui a aussi une liste « Comptes à fermer (départs) » (départs signés, colonne `Personnel.Depart_fait_bssiom` fausse).
- **Fiche de départ** : n'apparaît qu'une fois commencée par la RH (date saisie ou ligne `Depart` créée : `Personnel.Etat_depart` non vide) ; seule la RH voit les agents sans départ, pour pouvoir le commencer.
- **Bannette du bureau** masquée aux gestionnaires RH (verrou `VueBannette`) : elle ne montre que les fiches en attente chez un bureau ; la RH suit les fiches signées dans le Pilotage.
- **Agent affecté au BRC** : étape « RH seul » (formule `Personnel.Etape`), le BRC remplit toute la fiche lui-même, sans transmission ; la signature reste celle du chef (ou adjoint) du BRC.

## Campagne de tests des droits (2026-11-23, données vidées)
Comptes fictifs : admin.test, rh.dgom, rh.sma, chef.bcl, adjoint.bcl, chef.baei, bssiom, lecteur.bcl, contributeur.dgom, inactif, sansrole (+ un inconnu).
Circuit complet rejoué par les comptes eux-mêmes ; 36 contrôles, tous conformes après correction d'une faille (changement d'entité d'une fiche par une RH, corrigé sur 20 règles).
À noter : le rôle **Contributeur** n'a aucun droit d'écriture sur les fiches (il ne fait que lire) ; les gestionnaires lisent toute la liste des utilisateurs.

## Rôles métier propres à l'application
- **Chef / Adjoint** (Fonction) : signent les fiches des agents de leurs bureaux.
- **BSSIOM** : coche l'ouverture de chaque application après la signature de l'arrivée, et la fermeture des comptes au départ.

## Annuaire du personnel présent, exporté par n8n (2026-11-26)
- **Table** : `Personnel_summary_Courriel` (page 📇 Annuaire). Calculée par Grist : une ligne par courriel, rien à saisir ; la colonne `Present` dit si l'agent est présent (seuls les présents sont affichés et exportés).
- **Colonnes exportées** (texte, pour pouvoir sortir du document) : Courriel (clé de mise à jour), Nom, Prenom, Entite, Sous_direction, Bureau (nom de l'entité, ex. BSSIOM), Fonction (Chef, Adjoint ou Autres), Telephone, Piece.
- **Jamais exportées** : RIO, grade, statut, dates de fin de contrat et de départ, situation, matériel, accès informatiques, observations, signatures.
- **Droits** : lisible par toute personne inscrite et active ; les comptes de service (`…@serviceaccounts.invalid`, n8n) ne lisent que cette table, seulement les agents présents et sans la colonne technique `group` (lignes de Personnel) ; rien d'autre du document.
- **Pour n8n** : lire `GET /api/docs/<doc>/tables/Personnel_summary_Courriel/records`, faire correspondre par Courriel ; un agent absent de la table est parti : le désactiver dans les autres Grist, ne pas le supprimer.

## Plus de table Bureaux : les bureaux sont des entités (2026-11-26)
- `Gouv_Entites` d'Arrivées-Départs reprend la table de Gouvernance (directions, sous-directions, bureaux ; Id_DGOM, Courriel, Couleur, « Dans l'organigramme »), avec en plus ses colonnes propres (Libelle, Emetteur, Etape_bureau).
- `Personnel.Bureau`, `Arrivee.Bureau`, `Depart.Bureau` et `Gouv_Utilisateurs.Bureaux` désignent maintenant des entités. Ancienne table sauvegardée dans `arrivees-departs-widgets/sauvegardes/bureaux-avant-migration-2026-11-26.json`.
- **Différence voulue avec Gouvernance** : SMA (et son EM SMA) et CABMOM (et son Cabinet) restent des entités de tête, pas sous la DGOM : chacun a sa RH, et une RH de la DGOM voit toutes les sous-entités de la DGOM.
- Règle d'accès « Pilotage pour le chef et l'adjoint du BRC » : le BRC est l'entité n° 4 (`4 in user.Profil.Bureaux`).
- La RH (Gestionnaire, « Fait aussi la RH ») peut créer une entité depuis la fiche (bureau tapé à la main, rangé sous la direction de l'agent), comme avant avec les bureaux.
- Vérifié en « Voir en tant que » : chef BCL (voit son agent), chef BRC (Pilotage, tous les agents), RH SMA (ne voit pas l'agent DGOM).

## Équipes du BSSIOM (2026-11-27)
- Deux entités sous BSSIOM : **BSSIOM SI** et **BSSIOM Astrolab** (veille documentaire). n8n les recopie dans les Grist esclaves, comme toutes les entités MOM.
- Dans la bannette du BSSIOM (« Accès à ouvrir »), un choix **Équipe** apparaît pour un agent dont le bureau a des équipes. Le bureau de la fiche devient l'équipe choisie, et la sous-direction de l'agent reste juste (SDEPDE).
- Règle d'accès : la colonne `Personnel.Bureau` a son propre groupe de règles. La RH garde sa règle d'origine, et le rôle BSSIOM peut changer le bureau d'une fiche envoyée dont l'agent n'est pas parti.
- La propriété de tous les espaces de travail par le BSSIOM SI se règle dans le partage Grist (équipe, espaces), pas dans les entités.

## Droits par entité, plus de rôles (2026-11-27)
- `Gouv_Utilisateurs` d'AD n'a plus de colonnes Rôle, Actif, Périmètre, Qualité, Fait RH ni Accès Grist. Une sauvegarde complète a été faite juste avant : « Arrivées-Départs MOM – SAUVEGARDE avant droits par entité (27-11-2026) », même espace (`qEacKq5Gm118UvWZo5ZacR`).
- La place de chacun dans le circuit vient de l'organisation, par des colonnes calculées propres à AD :
  - **Est admin** : l'un des Administrateurs des Paramètres (les propriétaires du document ont tout de toute façon) ;
  - **Est RH** : rattaché à une entité cochée « Fait la RH » (`Gouv_Entites.RH`) : BRC pour la DGOM, RH SMA, RH CABMOM ;
  - **Est chef** : Fonction = Chef ou Adjoint (venue d'AD par n8n) ;
  - **Est BSSIOM** : rattaché à l'équipe BSSIOM SI ;
  - **Entités vues** : la direction pour la RH et les chefs (l'Entité d'un agent, dans les fiches, est sa direction), tout le MOM pour le BSSIOM, sinon l'entité et ses sous-entités ;
  - **Bureaux** (calculée) : l'entité du chef et ses équipes ; **Par bureau** : chef hors RH.
- Règles d'accès : 150 règles réécrites sur ces colonnes (16 retirées : rôles Contributeur et Lecteur, que personne n'avait). Les anciennes règles du panneau passent en « [Arrivées-Départs] », pour que le panneau des droits ne les écrase pas. Garde : sans place dans le circuit (admin, RH, chef, BSSIOM) → accueil seulement.
- Fiches et pilotage : `isAdmin`, `estRH`, `isChef`, `estBSSIOM` lisent ces colonnes. Testé en « Voir en tant que » : la RH de la DGOM voit les 6 agents de la DGOM ; le chef du BCL voit son agent ; le BSSIOM SI a sa bannette ; un simple agent ne voit que l'accueil.
- Les 9 comptes de test saisis à la main ont été remis d'aplomb : Gestionnaires vers BRC, RH SMA, RH CABMOM ; chefs et adjoints avec leur Fonction et leur bureau ; compte BSSIOM vers BSSIOM SI.

## Droits lus directement dans l'organisation (2026-11-27, suite)
- Plus de colonnes « Est RH », « Est chef », « Est BSSIOM » ni de case « Fait la RH » sur les entités : les règles d'accès et le code lisent directement l'organisation.
  - **RH** : la personne est rattachée directement au **BRC** (DGOM), au **SMA** ou au **CABMOM** (règle : `user.Profil.Entite in [BRC, SMA, CABMOM]`). Les entités « RH SMA » et « RH CABMOM » ont été retirées.
  - **Chef de bureau / adjoint** : d'après la **Fonction** (`user.Profil.Fonction in ["Chef", "Adjoint"]`) ; sinon « Autres ».
  - **Ouverture des comptes** : l'équipe **SI** du BSSIOM (`SI in user.Profil.Rattachements`).
- Les équipes du BSSIOM s'appellent **SI** et **ASTROLAB** (noms complets BSSIOM/SI et BSSIOM/ASTROLAB), dans AD et dans Gouvernance.
- Plus de colonne **Est admin** non plus : l'administrateur d'AD est le **propriétaire** du document (`user.Access == OWNER`). Restent seulement les colonnes calculées Entités vues, Bureaux et Par bureau, d'après l'entité et la fonction. Tests « Voir en tant que » refaits : chef du BCL et équipe SI OK.

## Équipes : seulement pour n8n, pas pour la signature (2026-11-27)
- Les équipes SI et ASTROLAB du BSSIOM servent à n8n (créer des Grist dont les propriétaires sont les agents de l'équipe SI, pas ceux d'ASTROLAB). Pour les fiches, elles comptent comme leur bureau.
- **Bureaux** (calculée) : un chef ou un adjoint rattaché à une équipe reste chef de **tout son bureau** (BSSIOM, SI et ASTROLAB). Une équipe se reconnaît à ce que son parent n'est ni la direction ni la sous-direction de la personne.
- **Par bureau** : faux pour l'équipe SI (elle voit tout le ministère pour ouvrir les comptes), comme pour la RH.
- Vérifié : Florent BALLU (chef de bureau, SI) et Aurélien BOUTHIER (adjoint, SI) signent pour BSSIOM, SI et ASTROLAB.

## Administrateur Grist au lieu des équipes SI / ASTROLAB (2026-11-27, remplace la section précédente)
- Plus d'équipes SI et ASTROLAB : le bureau garde son vrai nom, **BSSIOM** (entités retirées d'AD et de Gouvernance).
- La différence se fait par une case : **Personnel.Administrateur_Grist** (« Administrateur Grist »), une question Oui / Non posée sur la fiche d'arrivée **seulement si l'agent arrive au BSSIOM**. Elle servira à n8n (propriétaires des Grist créés) et donne l'ouverture des comptes.
- Gouv_Utilisateurs.Administrateur_Grist (formule propre à AD) relit la case sur la fiche de l'agent présent (par courriel) ; les règles d'accès utilisent `user.Profil.Administrateur_Grist`.
- Un administrateur Grist voit **toute sa direction**, et en plus les fiches **envoyées** des autres directions (SMA, CABMOM) pour y ouvrir et fermer ORION et MAARCH (10/12/2026). Il n'est pas limité à son bureau, comme la RH.
- Les 5 agents présents du BSSIOM ont la case cochée (état d'avant conservé).

## Tables Gouv_ identiques à Gouvernance (2026-11-27)
- **Gouv_Entites** et **Gouv_Utilisateurs** d'AD ont exactement les colonnes de la norme (même ordre, mêmes formules, mêmes libellés). Seule différence : Utilisateurs.Territoire, qui vient du module Territoires (non installé dans AD, choix de Quentin).
- Ce qui était propre à AD est sorti des tables de la norme :
  - **Réglages par direction** : plus de table Entites_AD (supprimée le 10/12/2026). Tout se déduit de l'arbre de Gouv_Entites et des entités RH (BRC, SMA, CABMOM, n° 4, 2, 3, les mêmes que dans les règles d'accès) : l'en-tête des fiches (Personnel.Emetteur) est le chemin de l'entité RH de la direction (DGOM/BRC, SMA, CABMOM) ; la RH signe elle-même (Signe_par_RH) quand la direction est elle-même l'entité RH (SMA, CABMOM) ; Personnel.Etape vaut « RH seul » dans ce cas ou pour un agent du BRC.
  - **Droits** : plus de colonnes Bureaux / Par bureau ni de variante d'Entités vues. Les règles d'accès l'écrivent directement : une personne voit les fiches de ses entités (Entités vues, norme) ; la RH (rattachée au BRC, au SMA ou au CABMOM), les chefs et adjoints et les administrateurs Grist voient aussi celles de leur direction (l'Entité d'une fiche est la direction) ; un chef ou adjoint, hors RH et administrateur Grist, ne voit que ses bureaux.
  - **Administrateur Grist** : case de la norme, recopiée par n8n depuis la fiche (Personnel, via la synthèse par courriel).
- Colonnes supprimées car inutiles : Gouv_Entites Id_DGOM, Organigramme, Libellé, Couleur ; Gouv_Utilisateurs Utilise (et sa règle). L'audit de toutes les colonnes d'AD (formules, règles, pages, code, n8n) n'a rien trouvé d'autre d'inutile.
- Tests « Voir en tant que » (27/11/2026) : FLB TEST (agent) ne voit que l'accueil ; Emilie PARRAIN (éditrice, administratrice Grist) voit les 6 agents de la DGOM. Florent BALLU est propriétaire : il voit tout, quelles que soient les règles.
- Corrigé : deux règles de l'annuaire (lu par n8n) utilisaient `user.Email.endswith(...)`, que Grist ne sait pas évaluer (page des règles « Invalide ») ; remplacé par « propriétaire sans ligne dans Utilisateurs » (le compte de service). La page « Entites_AD » est retirée du menu (table dans Données source).

- **Courriel au chef et à l'adjoint du bureau** (07/12/2026) : la RH prévient le bureau de l'agent par un courriel déjà rédigé qui s'ouvre dans sa messagerie (elle le relit et l'envoie) : tout seul à « Transmettre au bureau » (fiche d'arrivée à compléter et signer, lien vers la Bannette), avec le bouton « ✉️ Écrire au chef et à l'adjoint » quand la fiche de départ est à signer (matériel à récupérer, lien vers Agents de mon bureau), et « ✉️ Informer le chef et l'adjoint » en fin de circuit. Destinataires : agents présents du bureau dont la Fonction est Chef ou Adjoint (Personnel.Courriel), sinon la page Utilisateurs. Pas d'envoi automatique par serveur (mailto).
