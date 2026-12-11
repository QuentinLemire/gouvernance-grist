# Journal des décisions

Une entrée par décision, la plus récente en haut. Format : date, décision, raison, conséquences. Les points encore ouverts sont en bas.

---

### 2026-12-07 — Gouv_Utilisateurs est systématiquement la table asservie ; « Asservi » partout
**Décision de Quentin** : dans tout Grist de la norme, Gouv_Utilisateurs est la table asservie (esclave) au maître.
**Fait** : GOUV_Utilisateur traite tout Grist de Grist DGOM comme « Asservi » quand Synchro est vide ; seuls « Maître » et la
nouvelle valeur « Hors synchro » (exception explicite, ex. l'ancien Support archivé) y échappent. Un Grist sans
Gouv_Utilisateurs lisible n'est pas écrit (le bilan le signale). Les lignes saisies à la main (case décochée, ex. un externe)
restent possibles et ne sont jamais touchées. Libellé de la case `Ajout_n8n` : « Asservi » dans tous les documents lisibles
(Arrivées-Départs, ancien Support, InfographiesDGOM2, Gouvernance), comme dans la norme ; identifiant inchangé.

### 2026-12-07 — La norme installe toujours ses tables Gouv_…, Gouv_Utilisateurs est toujours le registre
**Décision de Quentin** : à l'installation de la norme, les tables sont toujours des `Gouv_…`. Une table de personnes déjà
présente (ex. `Utilisateurs`) n'est pas écrasée, mais `Gouv_Utilisateurs` devient la vraie table (registre).
**Fait** : `registre()` (gestion.js) et `registrePersonnes()` (norme.js) rendent toujours Gouv_Utilisateurs (attribut déjà
déclaré dessus, sinon `Profil`, ou `Profil_gouv` si « Profil » désigne déjà une autre table) ; la Maintenance ne remplace
plus le sujet 👥 Utilisateurs ni sa page, et retire l'ancienne clé `Table_utilisateurs` ; la page d'accueil lit Gouv_Utilisateurs.
**Attention** : dans une application qui avait son registre (OPCOM), inscrire les personnes dans Gouv_Utilisateurs avant
d'« Appliquer ces droits » (sinon les non-inscrits n'ont plus que l'Accueil).

### 2026-12-07 — Gouvernance remplacé par sa copie
Après la mise à jour du serveur Grist, Gouvernance est resté au schéma 47 et ne s'ouvrait plus (« MetaTableModel: tableData
not yet loaded »). **Décision de Quentin** : copie du document (passée au schéma 48), qui reprend l'adresse courte
`jQ3omn87Zkei` et le nom « 👑 Gouvernance » ; l'ancien devient `GouvernanceAncien0712` (« ANCIEN, bloqué au 07-12 »). Le robot
n8n est propriétaire de la copie ; flux, accueils et liens utilisent l'adresse courte et suivent sans modification.

### 2026-12-07 — Statistiques des Grist : widget simple
**Décision de Quentin** (après essai d'une page native) : un widget simple et efficace, `widget/statistiques.html`. Sept
chiffres cliquables (parc, actifs ≤ 30 j, dormants > 30 j, actifs non suivis, suivis sans référent, accès externes,
demandes ouvertes) : un clic montre la liste correspondante. Dessous, la liste des Grist suivis ; un clic ouvre la fiche
(état, dernière modification, accès et dernières visites, référents, demandes). Les colonnes formules ajoutées pendant
l'essai natif restent (Grist_Inventaire.Etat, Jours_sans_modif, Mois_modif ; Grist_DGOM.Inventaire, Derniere_modif, Etat,
Nb_referents, Jamais_venus, Demandes_ouvertes).
Le lien « Faire une demande au support » de l'accueil d'Arrivées-Départs pointait encore sur l'ancien support (page
épinglée sur un commit antérieur) : page remise à la dernière version.

### 2026-12-07 — Support : plus de règles de prise en charge ni de lien direct
**Décision de Quentin** : le BSSIOM répond lui-même à chaque demande et décide de la prise en charge ; les Grist créés
s'ajoutent à la main dans Grist DGOM. **Fait** : table Regles_prise_en_charge, page 📏 Règles, colonnes Criteres_remplis et
Prise_en_charge, règles d'accès associées supprimées ; Message_tchap sans critères ni prise en charge ; widget support sans
onglet Règles, sans verdict en direct ni champ « Lien direct » (accepterGrist retiré).

### 2026-12-07 — Support Grist DGOM fusionné dans Gouvernance
**Décision de Quentin** : tout le support (demandes, règles de prise en charge, référents) vit dans Gouvernance ; accepter
un Grist en y collant son lien met directement à jour le suivi des Grist (Grist DGOM).
**Fait** : tables Demandes, Referents, Regles_prise_en_charge recopiées (données comprises, bureaux recalés par nom : les
numéros d'entité diffèrent entre documents) ; Grist_suivis fondu dans Grist_DGOM (+ Pris_en_charge) ; page 🎫 Demandes
(widget support, accepterGrist) et 📏 Règles ; attribut Referent et règles du support ; matrice resserrée au BSSIOM
(entité 12) car elle donnait tout à la DGOM (entité 1), ce qui serait devenu un trou dès l'inscription des demandeurs.
Testé « en tant que » un agent hors BSSIOM : Accueil et Demandes seulement, sa ligne d'Utilisateurs, crée sa demande,
ne change ni statut ni Grist DGOM. Le document Support est gardé en archive (Synchro vidée dans Grist DGOM).
**Reste** : partager Gouvernance avec les agents qui feront des demandes (sans partage, le lien d'accueil ne s'ouvre pas).

### 2026-12-07 — Tout le socle en un clic sur un document vide
**Fait** : « Installer tout le socle et ranger le menu » pose désormais tout en un clic. Avant, chaque envoi de règles d'accès
(Est_moi, lignes asservies, visites, verrou) rechargeait la page au milieu de l'installation : seul Utilisateurs était créé, « incomplet ».
**Comment** : tous les sujets du socle sont installés ensemble, sans règles ; pages créées, menu rangé, pages standard renommées comme la norme ;
puis UN SEUL envoi final (planNorme dans maintenance.js) : règles de la norme, rattachement des outils à Gouv_Administration,
retrait de « Table1 » si elle est restée telle que Grist l'a créée (vide, colonnes A, B, C). « Réparer » utilise le même plan.
**Vérifié** sur un document neuf : 6 tables, 8 pages, 14 règles, aucun champ orphelin, rien à réparer ensuite.
Dès l'ouverture, la page Maintenance posée à la main prend son nom (« 🧱 Maintenance », widget « Maintenance ») ; posée dans la page
« Table1 » à côté de la grille, la page est gardée quand Table1 est retirée (vérifié).

### 2026-11-25 — Modèle DGOM reconstruit ; créer une application sans dupliquer Gouvernance
**Fait** : le Grist « 🧩 Modèle DGOM » (même lien) a été vidé puis remonté avec la procédure « document vierge » : page Maintenance,
« Installer » des trois sujets du socle, « Créer les pages du socle », droits standard appliqués (25 règles, garde comprise).
Ses tables avaient les anciens noms et ses pages pointaient vers des fichiers supprimés. Sauvegarde de l'ancien modèle : 10/11/2026.
**Principe** : on ne duplique jamais Gouvernance (source de la norme, avec ses propres données). La norme vient du dépôt
(publiée depuis Gouvernance) ; une application la reçoit soit par copie du Modèle, soit par la page Maintenance sur un document vierge.
**Corrections faites en route** (un document neuf les révélait) : valeurs de départ des Paramètres et de l'Accueil (`donnees/`) ;
pages brutes que Grist crée pour chaque nouvelle table retirées du menu ; opérations qui rechargent la page (règles d'accès,
mise en forme, changement de table d'un widget) faites en un seul envoi ou en dernier ; matrice des droits sans case « héritée ».

### 2026-11-24 — Arrivées-Départs passe aux outils d'administration
**Fait** : page 🧱 Maintenance ajoutée, puis « Mettre les pages à la dernière version » : Administration → santé du document,
Boîte à outils → Explorateur, Rôles et droits, Atelier et Aide créés ; colonne `Acces_Grist` ajoutée (« Réparer »).
Les outils sont posés sur la table-verrou `VueAdmin`, comme la page Administration : invisibles pour la RH et les chefs de bureau
(vérifié en « voir en tant que »). Pages métier et données non touchées. Sauvegarde de référence : 24/11/2026 15 h 29.
**Réglage propre à l'application** : `Roles_administration = BSSIOM` (le BSSIOM administre, pas un « Administrateur »).
**Reste à faire** : traçabilité en fin de table pour Personnel, Arrivee, Depart (Atelier). Le journal (`Gouv_Journal`) est gardé, sans page.

### 2026-11-24 — Le journal quitte le socle : module facultatif
**Décision** : le Journal d'administration (`journal.json`) n'est plus dans le socle. Il s'installe depuis la Maintenance (tables et page 📒 Journal)
pour une application qui a besoin d'un audit des actions d'administration. Retiré de Gouvernance.
**Raison** : dans Gouvernance, ses 28 lignes étaient du bruit technique (mises à jour de pages) ou des informations déjà ailleurs, et mieux :
colonnes `ModifiePar`/`ModifieLe`, *Historique du document › Activité* de Grist, historique Git pour la norme, fil des demandes pour le support.
Aucune ligne « droits appliqués », le seul cas où il aurait apporté quelque chose.
**Conséquences** : les outils n'écrivent au journal que s'il est installé (déjà le cas) ; la carte « journal » de la Maintenance (doublon) est retirée.

### 2026-11-24 — Plus de tableau de bord : Administration = santé du document ; Journal en page classique
**Décision** : le tableau de bord est supprimé. La page 🛡️ Administration affiche la santé du document (la page Santé séparée disparaît) ;
le journal devient une page Grist classique 📒 Journal (le plus récent en haut).
**Raison** : le tableau de bord ne faisait que répéter, en moins complet, ce que montrent les autres pages (Santé, Utilisateurs, Rôles et droits,
Maintenance) ; ses tuiles n'aidaient à aucune décision ; ses 8 dernières actions valaient moins qu'une table du journal filtrable.
**Conséquences** : la santé du document contrôle aussi les personnes (au moins un administrateur actif, un rôle pour chaque personne active,
courriels bien formés et uniques), dans `commun/norme.js` : le script d'audit le fait aussi.

### 2026-11-24 — Utilisateurs : une page Grist classique, pas un widget
**Décision** : la page 👥 Utilisateurs redevient une page Grist classique (annuaire trié par nom et fiche liée). L'outil « Utilisateurs » de la console est supprimé.
**Raison** : il n'apportait rien que Grist ne fasse déjà (filtres, modification, collage en masse, export) et faisait moins bien (courriel non modifiable,
colonnes Périmètre et Entités vues absentes). Règle générale : **pas de widget s'il ne fait pas gagner nettement en simplicité ou en ergonomie**.
**Conséquences** :
- nouvelle colonne calculée `Acces_Grist` (« Éditeur » ou « Lecteur », vide si inactif ou sans rôle) : l'accès à donner dans « Partager » (`utilisateurs.json` 2.1) ;
- mise en forme conditionnelle de `Courriel` : rouge si invalide, orange si en double (posée par la Maintenance en créant la page) ;
- « Mettre les pages à la dernière version » remplace l'ancienne page widget par la page classique.

### 2026-11-24 — Outils d'administration : une page par outil, règles de la norme écrites une fois
**Décision** : l'ancien panneau Administration et la Boîte à outils sont remplacés par des **outils séparés**, une page Grist chacun, sous Administration :
tableau de bord, Utilisateurs, Rôles et droits, Explorateur, Atelier, Santé du document, (Support), Maintenance, Aide.
Ils sont servis par une seule page légère (`console.html?module=…`) qui ne charge que l'outil affiché.
Les règles de conformité sont écrites **une seule fois** (`widget/commun/norme.js`), pour la page Santé et pour le script d'audit, qui en est fabriqué.
**Raison** : des pages légères et sans redondance ; un contrôle de la norme identique partout.
**Conséquences** :
- la Santé du document signale aussi les formules en erreur, les colonnes qui ne servent nulle part et les appels des widgets vers internet ;
  les bibliothèques choisies par la norme (DSFR, marked, DOMPurify, à version figée) y sont distinguées des sorties extérieures ;
- le tableau de bord ne contrôle plus la traçabilité (doublon de P2) : il renvoie vers la Santé ;
- la Maintenance reconnaît encore `administration.html`, `explorateur.html`, `atelier.html` et `boite-a-outils.html` ;
  « Mettre les pages à la dernière version » fait passer un tel document aux outils séparés (outils manquants créés, ancien panneau → tableau de bord,
  Boîte à outils → Explorateur) ;
- `explorateur.html` et `atelier.html` autonomes sont supprimés (doublons des modules de la console) ; `administration.html` et `boite-a-outils.html`
  aussi, une fois Arrivées-Départs basculé (24/11/2026).

### 2026-11-23 — Nouveau socle : Utilisateurs, Accueil, Journal (+ Boîte à outils)
**Décision** : le **socle** comprend Utilisateurs & Entités, la page d'accueil (avec Paramètres, qu'elle lit), le Journal d'administration, et les pages Accueil, Administration, Utilisateurs, Boîte à outils. **Hors socle**, à installer en un clic : Support, Documentation, Territoires.
**Conséquences** :
- la colonne `Entites.Territoire` passe du sujet Utilisateurs au sujet Territoires (`utilisateurs.json` 1.7, `referentiel_territoires.json` 1.3) : une application sans Territoires n'a plus cette colonne ;
- chaque sujet ne publie que ses propres colonnes d'une table partagée ;
- bouton « Installer » pour les pages Documentation et Support (tables comprises).
**Remplace** les deux décisions précédentes du jour sur les pages facultatives.

### 2026-11-23 — Socle et hors socle : Utilisateurs dans le socle, Boîte à outils à installer
**Décision** : les pages du **socle** sont Accueil (› Documentation, Support) et Administration (› **Utilisateurs**). La **Boîte à outils** (outil de développeur) est **hors socle** : elle a son propre bouton « Installer » dans Administration → Structure. **Territoires** reste installée (référencée par `Entites.Territoire`) mais n'a pas besoin de page.
**Raison** : la gestion des utilisateurs fait partie du socle ; ce qui n'en fait pas partie doit pouvoir s'ajouter en un clic, sans être imposé.
**Historique** : une première version rendait aussi Utilisateurs facultative ; annulée le jour même.

### 2026-11-23 — Menu : Documentation et Support sous l'Accueil ; une page de documentation modèle
**Décision** : dans le menu, **Documentation** et **Support** sont des sous-pages de **Accueil** (l'aide et le contact sont rangés avec la page d'entrée). À l'installation du sujet Documentation, une **page modèle « à modifier »** est créée (titre, objet, qui fait quoi, pas à pas, contact) ; le bouton « Nouvelle page » part du même canevas.
**Raison** : un menu plus logique, et une documentation qui ne démarre jamais vide.
**Conséquences** : bouton « Ranger le menu » du widget Administration ; `donnees/documentation.json` chargé par l'installateur si la table est vide.

### 2026-11-23 — Norme assouplie : nommage, rôles métier, widgets métier (P3, P5, P7)
**Décision** :
- **P3** : la convention de nommage s'impose au socle et aux nouvelles colonnes ; les colonnes métier existantes sont tolérées.
- **P5** : les rôles métier sont officiels à côté des rôles génériques, s'ils sont décrits dans la fiche de l'application.
- **P7** : les widgets métier peuvent rester dans le document s'ils n'ont qu'un seul code ; seuls les widgets génériques doivent venir du dépôt.
**Raison** : l'audit d'Arrivées-Départs montrait 181 colonnes sur 248 hors convention : tout renommer aurait réécrit toutes les formules, les 224 règles et les widgets pour un gain faible. Et publier le code métier sur un dépôt public n'est pas souhaitable.
**Conséquences** : le script d'audit classe ces cas en « toléré » ; le point ouvert sur les rôles métier est tranché.

### 2026-11-23 — Mise à la norme d'une application existante : par phases
**Décision** : (A) ajouts sans incidence — tables du socle qui ne dépendent pas des utilisateurs, traçabilité ; (B) Entites / Utilisateurs et droits ; (C) nommage. Chaque phase est vérifiée (formules, widgets) avant la suivante.
**Raison** : sur Arrivées-Départs, l'installateur complet aurait doublé des colonnes et posé des règles par-dessus 224 règles existantes.
**Appliqué** : phases A et B sur Arrivées-Départs (conforme 16/16 le 2026-11-23).

### 2026-11-23 — Plusieurs entités par personne : Entité + Périmètre (P5)
**Décision** : `Utilisateurs.Entite` reste le rattachement principal (une seule entité). On ajoute :
- `Perimetre` (liste d'entités, facultatif) : les autres entités que la personne gère ou consulte ;
- `Entites_vues` (formule) : l'entité principale + le périmètre + **toutes leurs sous-entités** (hiérarchie `Parent`).

Un **bureau est une sous-entité** (DGOM → BRC, BCL…) : pas de table Bureaux à part. Les règles d'accès s'écrivent `rec.Entite in user.Profil.Entites_vues`.
**Raison** : couvre les personnes à cheval sur plusieurs entités ou bureaux (cas d'Arrivées-Départs) sans rien casser dans les applications déjà à la norme (`Entite` est inchangée ; les deux colonnes s'ajoutent).
**Rejeté** : remplacer `Entite` par une liste (changement cassant : `Membres`, règles, widget Administration) ; garder une seule entité (chaque application réinventerait le cas).
**Conséquences** : `structure/utilisateurs.json` passe en version 1.6 ; colonnes ajoutées au Grist Gouvernance. À faire : afficher le périmètre dans le widget Administration.

### 2026-11-23 — Les widgets métier restent hors de la norme
**Décision** : la norme ne couvre que le cas général (tables du socle, principes). Les fiches et le pilotage d'Arrivées-Départs restent propres à l'application.
**Raison** : la gouvernance doit rester applicable à toutes les applications.

### 2026-11-23 — Un seul registre avec un état plutôt que des tables recopiées (P6)
**Décision** : dans Arrivées-Départs, `PersonnelParti` a été fusionnée dans `Personnel` (colonnes `parti`, `parti_le`, `valide_par`).
**Raison** : la recopie imposait deux tables identiques, des règles d'accès en double et des contrôles de cohérence (`archive_ok`, `controle_source`).
**Conséquence** : principe P6, à appliquer aux autres applications.

### 2026-11-23 — `ModifieLe` / `ModifiePar` se recalculent à chaque modification (P2)
**Décision** : `recalcWhen` = 2 pour ces deux colonnes, comme dans `structure/`.
**Raison** : dans le Grist Gouvernance elles étaient repassées en « à la création seulement » sur 5 tables, ce qui vidait la traçabilité de son sens. Corrigé dans le document ; la norme publiée était déjà juste.

### 2026-11-23 — Règles d'accès : une condition par groupe de colonnes
**Décision** : dans un groupe de colonnes, ne garder que les `+U` propres au métier (avec la condition d'entité intégrée) ; l'administrateur, le hors-entité et le refus final sont portés une seule fois par la table et par les règles par défaut.
**Raison** : Arrivées-Départs comptait 245 règles illisibles ; 133 après simplification, droits identiques.

### 2026-11-23 — Support : colonne `Demandeur` dans les commentaires
**Décision** : `Support_commentaires.Demandeur` (formule `$Demande.Demandeur`) ; la règle de confidentialité porte sur `rec.Demandeur`.
**Raison** : une règle d'accès ne lit pas une colonne à travers une référence (`rec.Demande.Demandeur`). Appliqué dans Gouvernance et Arrivées-Départs ; `structure/support.json` 1.7.

### 2026-11-23 — Publication : garde-fou contre une page périmée
**Décision** : le widget Administration porte `VERSION_WIDGET` (à changer à chaque modification) ; « Publier la norme » refuse si la version du dépôt est différente. Une table d'un sujet qui dépend d'un autre sujet définissant la même table est traitée comme « extension », même sans la marque.
**Raison** : le 2026-11-23, une publication faite avec une copie en cache (raw.githack) a remis `Entites.Territoire` dans Utilisateurs et retiré la marque `extension` de Territoires. Fichiers remis en état (Utilisateurs 1.9, Territoires 1.5).

### 2026-11-24 — Tables de la gouvernance préfixées `Gouv_`
**Décision** : `Gouv_Utilisateurs`, `Gouv_Entites`, `Gouv_Parametres`, `Gouv_Accueil`, `Gouv_Journal` (socle), `Gouv_Support`, `Gouv_Support_commentaires`, `Gouv_Documentation`, `Gouv_Territoires` (modules). Structure en version 2.0.
**Raison** : « Données source » trie les tables par identifiant ; le préfixe les regroupe (l'emoji du titre ne suffisait pas). Appliqué dans Gouvernance et Arrivées-Départs ; Grist a mis à jour formules, règles et attribut `user.Profil` ; widgets de la norme et code des applications adaptés.

### 2026-11-24 — Tables de la norme repérables dans « Données source »
**Décision** : 🧱 devant le nom des tables du socle, 🧩 devant celles des modules installés ; rien sur les tables de l'application. Posé par l'installateur (script et widget Administration).
**Raison** : distinguer d'un coup d'œil ce qui relève de la gouvernance. Le titre garde le nom exact de la table, car Grist recalcule l'identifiant d'après le titre : un libellé libre (« Socle · Entités ») avait renommé les tables en test.

### 2026-11-23 — Majuscule obligatoire et « Courriel »
**Décision** : toute colonne commence par une majuscule, colonnes métier existantes comprises (la tolérance est levée) ; une adresse s'appelle `Courriel` (`Utilisateurs.Email` → `Courriel`, `Email_cle` → `Courriel_cle`). L'audit (P3) le contrôle sans exception, hors colonnes techniques de Grist.
**Conséquence** : Arrivées-Départs renomme ses colonnes métier et adapte le code de ses widgets ; la variable `user.Email` de Grist reste telle quelle.

### 2026-11-23 — Gouvernance ne garde que le socle
**Décision** : les modules hors socle (Support, Documentation, Territoires) sont retirés du document Gouvernance, pages et tables ; leurs fichiers restent sur le dépôt et s'installent dans une application par le bouton « Installer ».
**Conséquence** : ces modules ne se modifient plus depuis Gouvernance (le bouton Publier ne les touche pas) ; les faire évoluer = modifier leur fichier `structure/…json` dans le dépôt.

### 2026-11-23 — Pages de la norme liées à un commit
**Décision** : les widgets standard sont chargés depuis un commit précis du dépôt, pas depuis la branche `main`. Administration → Structure affiche la version des pages et celle du dépôt, et les met à jour d'un clic.
**Raison** : par la branche, raw.githack sert l'ancienne version plusieurs minutes après un commit ; une page liée à un commit est servie immédiatement et ne change plus sans action de l'administrateur (mise à jour maîtrisée).

### 2026-11-23 — Onglet Structure : socle et modules
**Décision** : l'onglet Structure sépare le **socle** (vert « installé », « Réparer » si incomplet) et les **modules facultatifs** (Territoires, Support, Documentation : bouton « Installer » qui pose les tables, les données de référence et la page ; badge gris « installé » sinon).

### 2026-11-23 — Création du dossier `norme/`
**Décision** : les règles écrites, les décisions et les audits vivent dans ce dépôt, à côté de la structure.

---

## Points ouverts


- **Forme des noms de colonnes** : la norme mélange `Nom_complet` (mots séparés par `_`) et `CreeLe` (mots collés). Choisir une forme unique pour les nouvelles colonnes, sans renommer l'existant.
- **Bureaux en sous-entités** : dans les applications qui ont une table de bureaux propre (Arrivées-Départs), la passer en sous-entités de `Entites` — à faire quand une évolution le justifie.

## Documentation modifiable par les seuls propriétaires (2026-11-24)
**Décision** : la table `Gouv_Documentation` est lisible par les personnes inscrites (actives, avec un rôle) et modifiable uniquement par les **propriétaires du document**. Elle sort de la matrice des droits (comme `Gouv_Accueil`) et reçoit deux règles « [Gouvernance] Documentation », posées par l'Administration (garde ou « Appliquer les droits »). La page Documentation n'affiche « Nouvelle page » et « Modifier » qu'aux propriétaires.
**Raison** : la documentation engage l'application ; elle ne doit pas être modifiée par un rôle métier, même administrateur de l'application.

## Plus de carte « Sauvegardes » dans la Maintenance (2026-11-25)
**Décision** : la carte « Sauvegardes » (liste des versions, téléchargement d'une copie .grist) est retirée de la Maintenance.
**Raison** : elle faisait doublon avec Grist : les versions sont dans *Historique du document*, la copie se fait par *Enregistrer une copie* ou *Télécharger*.

## Registre des personnes propre à une application (2026-11-25)
**Décision** : une application existante qui a déjà sa table des personnes la **garde** (OPCOM : `Utilisateurs`, 226 personnes, plusieurs rôles par personne, 240 règles sur `user.Permission`). La norme s'y adapte : le registre est détecté dans les règles d'accès (attribut utilisateur par courriel) ; matrice des droits, garde, santé, simulation et page d'accueil l'utilisent ; plusieurs rôles par personne sont pris en charge (`"r" in user.X.Role`). `Gouv_Utilisateurs`, `Gouv_Entites` et la page 👥 Utilisateurs ne sont alors pas exigées.
**Raison** : migrer 226 personnes et réécrire 240 règles en production pour seulement changer de table ferait courir un risque sans bénéfice ; un seul registre reste un seul registre (P6).

## Plus de paramètre « Pages_retirees » (2026-11-25)
**Décision** : le paramètre `Pages_retirees` est supprimé : toutes les pages du socle (dont ❓ Aide) sont présentes dans chaque application. Seule exception, automatique : l'annuaire 👥 Utilisateurs n'est pas créé quand l'application garde son propre registre des personnes.
**Raison** : une page du socle retirée au cas par cas rend les applications différentes les unes des autres ; l'Aide sert à tous ceux qui administrent.

## Règles d'accès orphelines retirées automatiquement (2026-11-25)
**Constat** : dans OPCOM, « Ne leur montrer que l'accueil » échouait avec « Invalid tables in rules ». Deux règles visaient des tables qui n'existent plus (`Tests`, et une table de synthèse regroupée autrement). Grist refuse alors **tout** changement de règles d'accès, quel qu'il soit.
**Décision** : avant chaque enregistrement de règles, la norme retire les règles dont la table n'existe plus, et le note au journal. Le panneau 🔐 Rôles et droits les signale à l'avance.
**Raison** : ces règles ne protègent plus rien, et elles bloquent toute la gestion des droits.

## Module facultatif « Bureaux de la DGOM » et organigramme (2026-11-26)
**Décision** : pas de table à part. Le module complète le socle : il ajoute aux Entités `Id_DGOM` (identifiant de l'Outil cabDG, pour relier les documents entre eux), `Courriel` (secrétariat), `Couleur` et « Dans l'organigramme », et aux Utilisateurs `Fonction` (chef, adjoint…). Il remplit les Entités avec les directions, sous-directions et bureaux de la DGOM : une entité déjà présente (même nom) est seulement complétée, jamais écrasée. La page 🏢 Organigramme se dessine à partir des Entités et des Utilisateurs, avec le rendu de l'organigramme de l'Outil cabDG (vues entités seules / responsables / détaillée, recherche, replier).
Les lignes techniques de la source (« Tous », « · », « Direction ») et les structures hors DGOM (MOM, Cabinet, BDC, DEPAFI) ne sont pas reprises.
**Raison** : les entités servent déjà aux droits (qui voit quoi) et rattachent les personnes ; une seule table évite deux listes de bureaux à tenir à jour, et l'organigramme montre les vraies personnes. Première version avec une table `Gouv_Bureaux` séparée abandonnée le jour même, à la demande de Quentin.

## Champs de page orphelins retirés automatiquement (2026-11-26)
**Constat** : Gouvernance affichait « Unexpected error » (lastIndexOf / startsWith) à chaque chargement. 19 champs des pages d'outils (Administration, Rôles et droits, Maintenance, Aide) désignaient les colonnes de `Gouv_Journal`. Les outils avaient été rattachés à cette table, puis remis sur `Gouv_Parametres` quand le journal est sorti du socle ; leurs champs avaient été gardés, et ils ne pointaient plus sur rien une fois la table supprimée. Même cas dans la copie DEV d'OPCOM (3 champs).
**Décision** : quand la Maintenance change la table d'une section, elle retire d'abord ses champs (un widget en accès complet n'en a pas besoin). « Installer / Ranger le menu » et « Mettre les pages à la dernière version » retirent aussi tout champ qui désigne une colonne disparue, et le notent au journal.
**Raison** : un champ orphelin ne sert à rien et fait planter l'affichage de Grist ; on le corrige à la source et on répare l'existant sans rien demander.

## Organigramme rangé sous 👥 Utilisateurs, dans Administration (2026-11-26)
**Décision** : la page 🏢 Organigramme est placée en retrait sous 👥 Utilisateurs (et non plus sous l'Accueil) et s'ouvre sur la vue détaillée.
**Raison** : elle sert d'abord à voir, d'un coup d'œil, quelles personnes sont dans quel bureau ; c'est le complément de l'annuaire.

## Organigramme : chef et adjoint bien distingués (2026-11-26)
**Décision** : dans chaque case, le chef vient en tête avec une étiquette pleine (couleur du bureau), l'adjoint ensuite avec une étiquette en contour, puis un filet avant les autres membres. `Utilisateurs.Fonction` devient une liste de choix (Directeur, Sous-directeur, Chef de bureau, Adjoint au chef de bureau, Chef de mission…, et leurs adjoints).
**Raison** : en gras et demi-gras, chef et adjoint se confondaient ; une liste de choix évite les fautes de frappe qui empêcheraient de reconnaître le chef ou l'adjoint.

## Encadrement plutôt que Fonction (2026-11-26)
**Décision** : la colonne ajoutée aux Utilisateurs par le module Organigramme s'appelle `Encadrement` (Directeur, Sous-directeur, Chef de bureau, Adjoint au chef de bureau, Chef de mission, et leurs adjoints ; vide = agent). Dans Arrivées-Départs, la fiche d'arrivée a la même case (`Personnel.Encadrement`), remplie par le bureau à côté de la Fonction.
**Raison** : dans Arrivées-Départs, `Fonction` est déjà l'intitulé du poste en texte libre ; mélanger le poste et le niveau d'encadrement aurait rendu les deux illisibles. Mêmes libellés que les rôles d'Arrivées-Départs (« Chef de bureau », « Adjoint au chef de bureau »), pour que l'annuaire tiré des arrivées alimente l'organigramme sans conversion.

## Identifiant DGOM : des numéros qui se suivent (2026-11-26)
**Décision** : `Gouv_Entites.Id_DGOM` est calculé : 1, 2, 3… sans trou, dans l'ordre de l'organigramme (la direction, puis chaque entité suivie de ses sous-entités, par ordre alphabétique). Ajouter ou supprimer une entité renumérote les suivantes. La table est triée par cet identifiant dans « Données source ». Les données de départ désignent le parent par son nom, et non plus par l'identifiant de l'Outil cabDG.
**Raison** : demande de Quentin : une liste rangée et numérotée sans trou se lit d'un coup d'œil. Pour relier une entité depuis un autre document, utiliser son nom ; le numéro, lui, peut bouger.

## Plus de colonne Encadrement : c'est la Fonction (2026-11-26)
**Décision** : la colonne `Encadrement` est retirée (Utilisateurs dans la norme, Personnel dans Arrivées-Départs). L'organigramme lit `Fonction` : « Chef de bureau », « Sous-directeur »… en tête, « Adjoint au chef de bureau »… juste dessous. Dans la fiche d'arrivée, le champ FONCTION propose ces fonctions (on peut en taper une autre).
**Raison** : remarque de Quentin : « chef de bureau » est une fonction ; deux cases pour la même information se contredisent un jour ou l'autre.

## Annuaire d'Arrivées-Départs regroupé par courriel (2026-11-26)
**Décision** : la table de l'annuaire est regroupée directement par `Personnel.Courriel` (`Personnel_summary_Courriel`) ; une colonne `Present` ne garde que les agents présents (filtre de la page et règles d'accès). Plus de colonne technique « Annuaire ».
**Raison** : la clé de regroupement d'une table de synthèse prend le nom de la colonne source et ne se renomme pas ; regrouper par le courriel lui-même évite une colonne en double.

## Plus de colonne Périmètre dans Utilisateurs (2026-11-26)
**Décision** : `Gouv_Utilisateurs.Perimetre` est retirée de la norme (remplace la décision du 2026-11-23 « Entité + Périmètre »). `Entites_vues` = l'entité de la personne et toutes ses sous-entités. Quand quelqu'un doit voir d'autres entités, on le donne directement dans les règles d'accès (🔐 Rôles et droits).
**Raison** : demande de Quentin : une colonne de plus à remplir pour un cas rare, alors que les droits se règlent déjà dans le panneau des droits. Arrivées-Départs l'utilise encore (compte BSSIOM : DGOM + SMA + CABMOM) : à basculer sur une règle d'accès avant de la retirer.

## Administration visible des seuls propriétaires (2026-11-26)
**Décision** : nouveau sujet du socle `administration` : la table `Gouv_Administration` (vide, sert de verrou), lisible par les seuls propriétaires du document. Les pages d'administration (🛡️ Administration, Rôles et droits, Explorateur, Atelier, Maintenance, Aide) y sont rattachées : Grist cache une page à qui ne peut pas lire sa table. Deux règles [Gouvernance] aux conditions opposées (`user.Access == OWNER` lit, `user.Access != OWNER` rien) : leur ordre ne compte pas. Posées par « Installer tout le socle et ranger le menu » et par « Appliquer ces droits ».
**Raison** : demande de Quentin : l'administration ne regarde que les propriétaires. Remplace l'ancien rattachement à Gouv_Parametres (lisible par tous : la page d'accueil en a besoin) ou à une table-verrou propre à l'application (VueAdmin dans Arrivées-Départs, lisible par le rôle BSSIOM).
**À savoir** : 👥 Utilisateurs et 🏢 Organigramme, rangées sous Administration, restent visibles de ceux qui ont le droit de lire leur table (matrice des droits).

## Plus de boutons de renvoi dans l'administration (2026-11-26)
**Décision** : les boutons « Corriger → » de la santé du document, « Ouvrir l'Atelier → », « Installer → » et les « Ouvrir … → » de l'Aide sont retirés ; la carte Traçabilité de la Maintenance (un simple renvoi vers l'Atelier) aussi. Les outils montrent ce qui cloche ; on ouvre soi-même l'outil voulu dans le menu.
**Raison** : demande de Quentin : ces boutons ne corrigeaient rien, ils changeaient seulement de page ; l'important est de voir clairement le problème.

## Administrateurs : 3 personnes choisies, plus de Roles_administration (2026-11-26)
**Décision** : le paramètre `Roles_administration` (un ou plusieurs rôles) est remplacé par `Administrateurs` : jusqu'à 3 personnes, choisies dans 3 menus déroulants de Maintenance › Paramètres parmi les personnes actives du registre. Ils ont tous les droits sur les tables gérées par la matrice (règle `user.Email in [...]`, posée par « Appliquer ces droits », après la règle qui cache les jetons) et gèrent toutes les demandes de support. Les pages d'administration restent réservées aux propriétaires du document. La santé du document vérifie qu'au moins un administrateur choisi est actif.
**Raison** : demande de Quentin : désigner nommément qui administre, plutôt qu'un rôle que n'importe qui peut recevoir.

## Module facultatif « Annuaire » : la synchronisation n8n n'écrit plus dans les Utilisateurs (2026-11-26) — remplacée le même jour, voir plus bas
**Décision** : nouveau module `annuaire` : table `Gouv_Annuaire` (Nom, Prénom, Courriel, Entité, Fonction, Téléphone, Pièce, Présent + traçabilité) et page 📇 Annuaire (liste Grist en lecture). Elle est remplie chaque matin par n8n depuis l'annuaire d'Arrivées-Départs : arrivants ajoutés, changements reportés, partis marqués « non présents » (jamais supprimés). Règles [Gouvernance] : écriture par le seul compte de service, lecture pour les personnes inscrites, rien pour les autres (conditions qui s'excluent ; test du compte de service sans méthode : `"@serviceaccounts.invalid" in user.Email`). L'organigramme lit l'annuaire quand il existe.
**Raison** : la première version de la synchro mettait tous les agents dans `Gouv_Utilisateurs`, qui dit qui utilise l'application et avec quel rôle : des centaines de lignes sans rôle auraient noyé les vrais utilisateurs et touché aux droits. L'annuaire (qui est qui) et les utilisateurs (qui a quels droits) restent séparés.

## « Réparer » remet en référence les colonnes changées en texte (2026-11-26)
**Décision** : après avoir recréé une table manquante, « Réparer » / « Installer » remet en référence toute colonne que la norme déclare `Ref:` et qui est devenue du texte, en retrouvant chaque ligne par son nom affiché (`visibleCol`). Un nom introuvable laisse la case vide.
**Raison** : vu dans Gouvernance : `Gouv_Entites` supprimée par erreur, Grist a changé `Gouv_Utilisateurs.Entite` et `Gouv_Annuaire.Entite` en texte (« BSSIOM »). Recréer la table ne suffisait pas : les droits (`Entites_vues`) et l'organigramme restaient cassés.

## Recensement des Grist de la DGOM : hors norme, dans Gouvernance seulement (2026-11-26)
**Décision** : Gouvernance a deux tables hors norme (sans préfixe `Gouv_`, jamais publiées) : `Grist_DGOM`, la liste des Grist de la DGOM (nom + lien, saisis à la main), et `Grist_Acces`, une ligne par personne et par Grist (courriel, nom, rôle réel), écrite par n8n. Le type (Interne, Ancien agent, Externe, Compte de service, Public) est calculé par formule d'après `Gouv_Annuaire`. Pages 🗂️ Grist DGOM et 📊 Statistiques. Le flux n8n `GOUV_Annuaire` ne traite plus que les Grist de cette liste (plus de recherche automatique) : il y recense les accès et, si le Grist a les modules de la norme, y recopie les entités et l'annuaire d'Arrivées-Départs.
**Raison** : demande de Quentin : un endroit unique qui centralise les Grist de la DGOM et compte les utilisateurs internes (agents d'Arrivées-Départs) et externes.
**À savoir** : Grist ne montre la liste complète des membres d'un document qu'à ses propriétaires : le compte de service doit être **propriétaire** de chaque Grist recensé, sinon la ligne affiche « Incomplet ».

## L'annuaire sort de la norme : table hors norme Utilisateurs_DGOM dans Gouvernance (2026-11-26)
**Décision** : le module facultatif `annuaire` (`Gouv_Annuaire`) est retiré de la norme : fichier de structure, page 📇 Annuaire, règles d'accès propres. Dans Gouvernance, la table devient `Utilisateurs_DGOM`, hors norme, comme `Grist_DGOM` et `Grist_Acces` : page 👥 Utilisateurs DGOM sous 🗂️ Grist DGOM. Elle contient le personnel présent d'Arrivées-Départs et elle est remplie par le seul flux n8n `GOUV_Annuaire`. Elle sert à classer les accès recensés : interne, ancien agent ou externe. n8n ne copie plus l'annuaire dans les autres Grist ; il y recopie seulement les entités (`Gouv_Entites`, qui reste dans la norme). L'organigramme lit seulement `Gouv_Utilisateurs`.
**Raison** : demande de Quentin : l'annuaire du personnel est une donnée de centralisation de Gouvernance, alimentée par n8n, pas une table que chaque application doit porter.

## Entités et rattachement des utilisateurs tenus par n8n depuis Arrivées-Départs (2026-11-26)
**Décision** : dans chaque Grist de la liste de Gouvernance (`Grist_DGOM`) qui a `Gouv_Entites`, le flux n8n `GOUV_Annuaire` recopie les entités d'Arrivées-Départs. Elles sont rapprochées par leur nom, avec leur rattachement (Parent), leur courriel, leur couleur et la case Organigramme. Une entité qui n'existe que dans le Grist n'est jamais touchée. Le flux relie ensuite chaque utilisateur (`Gouv_Utilisateurs`) qui est un agent présent d'Arrivées-Départs à son entité : son bureau, sinon sa sous-direction, sinon sa direction. Il n'écrit que la colonne `Entite` : jamais le rôle ni « Actif », et il n'ajoute aucune ligne. Tout part en un seul envoi par Grist (tout ou rien). Dans Gouvernance, `Utilisateurs_DGOM.Rattachement` montre l'entité et toutes celles au-dessus (ex. DGOM/SDAJI/BCL).
**Raison** : demande de Quentin : gérer des droits fins. Les droits de la norme partent de `Gouv_Utilisateurs.Entite` (`Entites_vues` = l'entité et ses sous-entités) : il faut que chaque agent soit rattaché à la bonne entité partout, d'après la source RH.
**À savoir** : le compte de service doit pouvoir écrire `Gouv_Entites` et `Gouv_Utilisateurs` dans chaque Grist ; sinon l'envoi est refusé et l'erreur apparaît dans le bilan du flux.

## Le module « Bureaux de la DGOM et organigramme » sort de la norme (2026-11-27)
**Décision** : retirés de la norme : le sujet `bureaux_dgom` (colonnes Id_DGOM, Courriel, Couleur, Organigramme des Entités), ses 28 bureaux de référence (`donnees/bureaux_dgom.json`), le widget `organigramme.html` et sa page 🏢 Organigramme. Dans Gouvernance, la page est retirée ; les colonnes restent, rien n'est effacé.
**Raison** : demande de Quentin. Les entités viennent maintenant d'Arrivées-Départs, recopiées par n8n : le jeu de bureaux livré avec la norme fait doublon, et l'organigramme n'est plus utile. Aucun autre Grist n'utilisait le widget.

## Gouv_Utilisateurs devient l'annuaire dans Gouvernance et Arrivées-Départs (2026-11-27)
**Décision** : la table hors norme `Utilisateurs_DGOM` est supprimée (elle était vide). Dans Gouvernance et dans Arrivées-Départs, n8n inscrit dans `Gouv_Utilisateurs` tous les agents présents d'Arrivées-Départs. Ils arrivent **sans rôle** : les droits se donnent toujours à la main. Les lignes créées par n8n suivent Arrivées-Départs (nom, entité, fonction…) et sont désactivées (« Actif » décoché) au départ de l'agent. Une ligne saisie à la main n'est reliée qu'à son entité, et marquée Agent DGOM = Présent / Parti si la colonne existe. Dans les autres Grist de la liste, n8n relie seulement les personnes déjà inscrites à leur entité. Gouvernance a trois colonnes propres, hors norme : Téléphone, Pièce, Agent DGOM. Le type des accès recensés (Interne, Ancien agent, Externe) se lit dans Agent DGOM. Ceci remplace la séparation annuaire / utilisateurs du 2026-11-26.
**Raison** : demande de Quentin : une seule liste de personnes par Grist, tenue par la source RH.
**À savoir** : une personne inscrite et active mais sans rôle n'a que les droits de base du document. Elle ne peut rien ouvrir si le Grist ne lui est pas partagé.

## Entités : trois têtes, MOM, Territoires, Externes (2026-11-27)
**Décision** : une seule arborescence d'entités pour toutes les personnes, internes ou non :
- **MOM** (ministère des Outre-mer), puis DGOM, SMA, CABMOM et leurs sous-directions et bureaux : tenus dans Arrivées-Départs, la source RH ;
- **Territoires**, puis les 13 territoires (et dessous, les services de chaque territoire) : tenus dans Gouvernance ;
- **Externes**, puis chaque organisme (ADEME, AFD…) : tenu dans Gouvernance.
n8n recopie les trois branches dans chaque Grist de la liste (`Grist_DGOM`). Arrivées-Départs ne reçoit pas les branches de Gouvernance. Les droits fins restent ceux de la norme : chacun voit son entité et ses sous-entités (`Entites_vues`).
**Raison** : demande de Quentin : rattacher aussi les personnes hors DGOM, sans créer de « territoire DGOM » (la DGOM est nationale).
**À savoir** : dans Arrivées-Départs, la sous-direction d'un agent se calcule maintenant à partir de sa direction et non du haut de l'arbre. La liste des bureaux d'une fiche sans direction exclut MOM et les directions.

## Utilisateurs : cases MOM et « Ajouté par n8n » ; Téléphone, Pièce, Fonction dans la norme (2026-11-27)
**Décision** : `Gouv_Utilisateurs` reçoit dans la norme Fonction, Téléphone, Pièce et deux cases :
- **MOM** : personne du ministère, venue d'Arrivées-Départs ;
- **Ajouté par n8n** (`Ajout_n8n`) : n8n ne modifie **que** ces lignes. Une ligne saisie à la main dans un Grist esclave n'est jamais modifiée ni supprimée, pas même son entité. Pour la confier à n8n, on coche sa case.
Les agents qu'inscrit n8n ont les deux cases cochées et aucun rôle. Un agent parti est désactivé, jamais supprimé. La case remplace le test « Créé par = compte de service » et la colonne Agent DGOM de Gouvernance. Le type des accès recensés se lit dans MOM et Actif. Les colonnes de l'ancien organigramme (Id DGOM, Courriel, Couleur, Organigramme) sont retirées des entités de Gouvernance.
**Raison** : demande de Quentin. On voit d'un coup d'œil qui est du ministère et ce que n8n a le droit de toucher. La norme publie des structures de tables (colonnes vides), jamais les données d'un document : c'est n8n qui remplit ces colonnes.

## La norme ne publie que des structures, jamais de données (2026-11-27)
**Décision** : le dossier `donnees/` est supprimé : plus de paramètres de départ, de message « accès réservé », de page de documentation modèle ni de liste des 13 territoires installés avec un sujet. « Installer » et « Réparer » (et `scripts/installer-gouvernance.js`) créent les tables et les colonnes, vides. Les paramètres lus par les pages (Nom_application, Direction, Contact_support, Logo_DGOM) sont toujours proposés dans Maintenance › Paramètres : la case est vide, et la ligne se crée à la première saisie.
**Raison** : demande de Quentin : la norme publie des structures de tables ; les données appartiennent à chaque document, ou arrivent par n8n (utilisateurs, entités).
**À savoir** : la page d'accueil d'un document neuf affiche ses textes par défaut tant que les Paramètres sont vides. Le module Territoires ultramarins installe une table vide.

## Utilisateurs : Direction et Sous-direction calculées, plus de colonne Accès Grist (2026-11-27)
**Décision** : `Gouv_Utilisateurs` reçoit deux colonnes calculées à partir de l'Entité choisie : **Direction** (l'entité juste sous la tête de l'arbre : MOM/DGOM/… → DGOM ; Territoires/Guadeloupe/… → Guadeloupe) et **Sous-direction** (l'entité juste sous la direction, quand la personne est dans une sous-direction). Les têtes MOM, Territoires et Externes sont reconnues par leur nom : le calcul reste juste avec ou sans MOM au-dessus. La colonne **Accès Grist** est retirée de la norme. Elle déduisait du rôle un niveau de partage Grist (Éditeur, Lecteur) que personne n'utilisait : le vrai partage se lit dans Grist, et dans le recensement des accès de Gouvernance.
**Raison** : demande de Quentin : voir d'un coup d'œil la direction et la sous-direction de chacun.
**À savoir** : « Réparer » ne supprime jamais de colonne ; dans un document existant, Accès Grist reste jusqu'à ce qu'on l'enlève à la main.

## Utilisateurs : même structure que l'annuaire d'Arrivées-Départs (2026-11-27)
**Décision** : `Gouv_Utilisateurs` reprend l'ordre de l'annuaire du personnel présent d'Arrivées-Départs : Courriel, Nom, **Prénom** (nouvelle colonne), Téléphone, Direction (« Entité » dans AD), Sous-direction, Entité (« Bureau » dans AD : l'entité précise, qui sert aux droits), Fonction, Pièce. Viennent ensuite les deux cases MOM et Ajouté par n8n, puis ce qui sert aux droits (Rôle, Actif, Entités vues, contrôles du courriel) et la traçabilité. n8n écrit le nom et le prénom séparément.
**Raison** : demande de Quentin : une seule forme de fiche personne, de la source RH jusqu'aux Grist esclaves.

## Utilisateurs : plus de Téléphone ni de Pièce (2026-11-27)
**Décision** : Téléphone et Pièce sont retirés de `Gouv_Utilisateurs` (norme et Gouvernance), et n8n ne les recopie plus. Utilisateurs : Courriel, Nom, Prénom, Direction, Sous-direction, Entité, Fonction, MOM, Ajouté par n8n, puis Rôle, Actif et le reste des droits.
**Raison** : demande de Quentin : ces informations ne servent à rien dans les applications ; elles restent dans Arrivées-Départs.

## Les droits se donnent par entité : plus de colonne Rôle dans la norme (2026-11-27)
**Décision** : `Gouv_Utilisateurs.Role` est retiré de la norme (Utilisateurs version 3.0). Les droits se donnent par **entité** : direction, sous-direction, bureau, territoire, organisme externe. Nouvelle colonne calculée **Rattachements** : l'entité de la personne et toutes celles au-dessus (BSSIOM → SDEPDE → DGOM → MOM). Le panneau 🔐 a une colonne par entité ; la règle écrite est `user.Profil.Actif and <id> in user.Profil.Rattachements`. Un droit donné à DGOM vaut pour tout le personnel de la DGOM, un droit donné à BSSIOM pour ce seul bureau ; si plusieurs s'appliquent, le plus large l'emporte. « Inscrit » = actif et rattaché à une entité. La santé contrôle « personnes actives sans entité ». Les administrateurs restent les 3 personnes choisies dans les Paramètres.
Table Utilisateurs dans un ordre logique : identité (Prénom, Nom, Courriel, Fonction), rattachement (Direction, Sous-direction, Entité), statut (Actif, MOM, Ajouté par n8n), puis le calculé (Rattachements, Entités vues, contrôles du courriel) et la traçabilité.
**Raison** : demande de Quentin : les droits fins se font avec l'organisation (entités, sous-directions, bureaux), pas avec un rôle à tenir à la main.
**À savoir** : une application qui garde une colonne Rôle (OPCOM, Arrivées-Départs et leurs rôles métier) garde une matrice par rôle : le panneau choisit tout seul. Dans Gouvernance, les anciennes règles « Administrateur » (que les 6 personnes avaient) sont devenues « entité DGOM : tous les droits », et celles des rôles que personne n'avait ont été retirées.

## Plus de colonne Actif dans Utilisateurs : n8n supprime les agents partis (2026-11-27)
**Décision** : `Gouv_Utilisateurs.Actif` est retiré de la norme (Utilisateurs version 3.1). Un agent parti d'Arrivées-Départs est **supprimé** par n8n, mais seulement si sa ligne a été ajoutée par n8n. Une ligne saisie à la main n'est jamais supprimée par n8n : on l'efface soi-même quand la personne n'a plus rien à faire dans l'application. « Inscrit » = présent dans la table et rattaché à une entité. L'effectif d'une entité (`Gouv_Entites.Nbre`) compte toutes les personnes rattachées. Dans Gouvernance, le type des accès recensés n'a plus que Interne / Externe / Compte de service / Public : un agent parti qui garde un accès apparaît comme Externe. La colonne Anciens agents de Grist_DGOM est retirée.
**Raison** : demande de Quentin : la liste des personnes suit la base RH du ministère ; une case « Actif » à tenir en plus ne sert à rien.
**À savoir** : le panneau des droits et la santé du document gèrent un registre avec ou sans colonne Actif. Arrivées-Départs et OPCOM gardent la leur.

## Journal : un vrai journal des modifications, relevé par un widget (2026-11-27)
**Décision** : le module Journal (`Gouv_Journal`, version 3.0) note toutes les modifications du document, une ligne par changement : Date, Auteur, Action (Ajout, Modification, Suppression, Structure, Droits), Table, Ligne, Colonne, Avant, Après, Détail, et État du document (jusqu'où le relevé est allé). En haut de la page 📒 Journal, le widget `journal.html` relève les changements à chaque ouverture et sur son bouton « Relever maintenant ». Il demande à Grist la différence entre l'état du dernier relevé et l'état actuel (API REST `/states` et `/compare`, avec le jeton du widget), et reprend là où le précédent relevé s'est arrêté. Ne sont notés ni les colonnes calculées, ni la traçabilité, ni le journal lui-même. Au-delà de 500 changements, un relevé résume. Les actions des outils d'administration y sont toujours notées.
**Raison** : demande de Quentin : un vrai historique de ce qui a été fait sur le document, avec Grist seul (sans n8n).
**À savoir** : Grist donne les changements, pas leur auteur. Pour un ajout ou une modification, l'auteur est le « Modifié par » de la ligne (le dernier, si plusieurs personnes l'ont modifiée entre deux relevés). Pour une suppression, la structure ou les droits, il est « inconnu ». Le journal ne se remplit que quand un propriétaire ouvre la page (lire l'historique demande d'être propriétaire). Si l'état du dernier relevé a disparu de l'historique de Grist, le relevé le signale. L'historique exact reste dans Grist : « Historique du document ».

## Recensement d'après les utilisateurs de chaque Grist, flux n8n en nœuds Grist (2026-11-27)
**Décision** : le flux n8n `GOUV_Utilisateur` n'utilise plus que des nœuds Grist (lire, créer, modifier, supprimer des lignes). Le recensement de Gouvernance (`Grist_Acces`, page 📊 Statistiques) ne vient plus du partage des documents (API `/access`) mais de la table Utilisateurs de chaque Grist de la liste : une ligne par personne qui a un rôle (ou une entité, là où les droits passent par les entités). **Interne** si la case MOM est cochée, sinon **Externe**. Le compte de service n'est pas compté. Colonnes : Rôle / entité (texte), Type (Interne, Externe, écrit par n8n). n8n ne recopie que les entités MOM d'Arrivées-Départs. Les entités des personnes hors MOM (territoires, organismes externes) sont saisies à la main dans chaque Grist, comme ces personnes, et n8n ne les touche jamais.
**Raison** : demande de Quentin : un flux lisible avec des nœuds Grist ; les externes sont les utilisateurs hors MOM qui ont un rôle.
**À savoir** : dans n8n, chaque lecture a l'option « Execute Once ». Sans elle, un nœud Grist relit la table pour chaque ligne reçue, et les lectures se multiplient (8 836 lectures au premier essai, arrêté). L'ancienne version HTTP reste dans `construire-flux-http.py` (dépôt privé).

## Entités = organisation de la D seulement ; le territoire se porte sur les personnes (2026-11-27)
**Décision** : `Gouv_Entites` ne contient que l'organisation du ministère : MOM, ses directions, sous-directions, bureaux et équipes, recopiés d'Arrivées-Départs par n8n. Plus de branches « Territoires » ni « Externes » (supprimées de Gouvernance, elles ne servaient à personne). Externe ou non se lit dans la case MOM. Le territoire d'une personne hors MOM se saisit dans la nouvelle colonne **Utilisateurs.Territoire** (module Territoires ultramarins, qui ne l'ajoute plus aux Entités). Ces personnes sont saisies à la main, n8n ne les touche pas. Le recensement de Gouvernance note le territoire de chacun, et 📊 Statistiques compte les utilisateurs **par territoire**.
**Raison** : demande de Quentin : les entités décrivent la D ; les gens des territoires se rattachent à leur territoire, pour les compter et savoir d'où ils viennent.

## Flux n8n simplifié ; plus d'état ni de date dans la liste des Grist (2026-11-27)
**Décision** : le flux `GOUV_Utilisateur` est refait en 24 nœuds, chacun nommé par ce qu'il touche (« Maître : … », « Liste : … », « Entités : … », « Utilisateurs : … », « Recensement : … »). Un seul calcul produit toutes les écritures, et un aiguillage les envoie au bon nœud Grist. Le recensement d'un Grist est effacé puis réécrit à chaque passage. La liste `Grist_DGOM` n'a plus de colonnes État ni Lu le : le bilan du flux et l'historique de n8n disent ce qui s'est passé. Un Grist avec une colonne Rôle ne recense que les personnes qui ont un rôle ; sans colonne Rôle, celles qui ont une entité.
**Raison** : demande de Quentin : reprendre le flux depuis le début, ne garder que l'utile, et savoir d'un coup d'œil sur quoi agit chaque nœud.

## Entités : case « Ajouté par n8n », comme pour les utilisateurs (2026-11-27)
**Décision** : `Gouv_Entites` reçoit dans la norme la case **Ajouté par n8n** (`Ajout_n8n`). n8n crée les entités d'Arrivées-Départs qui manquent (case cochée) et ne rattache (Parent) **que** les entités cochées. Une entité créée à la main n'est jamais modifiée ni supprimée par n8n, même si elle porte le même nom qu'une entité d'Arrivées-Départs. n8n ne crée pas de doublon de son nom : les personnes y sont rattachées comme d'habitude. Dans Gouvernance, les 33 entités existantes venaient toutes d'Arrivées-Départs (par n8n ou par l'ancien module Bureaux) : elles ont été cochées. La case existe aussi dans Arrivées-Départs (le maître), où elle reste décochée.
**Raison** : demande de Quentin : n8n ne touche que ce qu'il a ajouté, pour les entités comme pour les utilisateurs.

## Page 👥 Utilisateurs : la même partout (2026-11-27)
**Décision** : « Ranger le menu » (Maintenance) remet aussi en forme les pages natives déjà présentes (Utilisateurs, Journal), et plus seulement celles qu'il crée. Modèle : la page Utilisateurs de Gouvernance, une **liste seule** (sans fiche à droite) titrée « Utilisateurs », triée par nom, avec les colonnes Prénom, Nom, Courriel, Fonction, Direction, Sous-direction, Entité, Territoire (si le module est installé), MOM, Ajouté par n8n. Seul l'affichage change. Appliquée à Arrivées-Départs le même jour (sa section verrou « VueAdmin », repliée, est gardée).
**Raison** : demande de Quentin : la même vue des utilisateurs dans Gouvernance, Arrivées-Départs et toute application de la norme.

## Nb utilisateurs d'une entité : total avec les entités en dessous (2026-11-27)
**Décision** : Gouv_Entites.Nbre compte les personnes de l'entité **et de toutes celles en dessous** (`lookupRecords(Rattachements=CONTAINS(rec.id))`) : un parent affiche le total de ses enfants (BSSIOM = BSSIOM + SI + ASTROLAB, DGOM = toute la direction). « Membres » suit la même règle : la liste des personnes de l'entité et de toutes celles en dessous. Utilisateurs 3.4 (publiée le 27/11/2026).
**Raison** : demande de Quentin, pour lire les effectifs à chaque niveau de l'organisation.

## Fonction : liste fermée (2026-11-27)
**Décision** : Gouv_Utilisateurs.Fonction devient un **menu déroulant** (Choice) : Chef de bureau, Adjoint au chef de bureau, Agent. Même liste pour Personnel.Fonction dans Arrivées-Départs (fiche d'arrivée : menu au lieu d'un champ libre). Valeurs existantes corrigées (« agent » → « Agent »).
**Raison** : demande de Quentin : les droits lisent la fonction telle quelle (chef ou adjoint signe pour son bureau) ; une liste fermée garantit la même écriture (majuscules comprises) partout.

## Compte de service : propriétaire, pas utilisateur (2026-11-27)
**Décision** : le compte de service (n8n) n'a pas de ligne dans Gouv_Utilisateurs ; il est **propriétaire** des documents qu'il traite. Les propriétaires passent avant la règle « pas de profil » : il garde l'accès.
**Raison** : demande de Quentin ; ce n'est pas une personne, il n'a ni entité ni fonction. Dans Gouvernance il n'était qu'éditeur (droit hérité de l'espace) : passé propriétaire du document, sinon la règle « pas de profil » l'aurait bloqué.

## Plus d'entité MOM ; noms complets avec « - » (2026-11-27)
**Décision** : l'arbre des entités a trois têtes, **DGOM, SMA et CABMOM** (plus de racine MOM). Direction = la tête de l'arbre au-dessus de l'entité ; Sous-direction = l'entité juste dessous. Les noms complets s'écrivent avec des tirets (DGOM-SDAJI-BCL). La case MOM des utilisateurs reste (personnes du ministère inscrites par n8n). Publié : Utilisateurs 3.6.
**Raison** : demande de Quentin ; MOM n'apportait rien à l'arbre et les directions restent séparées.

## Utilisateurs : Administrateur Grist, Est moi ; Entités : Utilisée (2026-11-27)
**Décision** : la norme ajoute Gouv_Utilisateurs.**Administrateur_Grist** (case, recopiée par n8n depuis Arrivées-Départs : ouvre les comptes, propriétaire des Grist créés), Gouv_Utilisateurs.**Est_moi** (vrai sur la seule ligne de la personne connectée grâce à une règle de colonne : les widgets savent qui est connecté) et Gouv_Entites.**Utilise** (« Utilisée » : personnes rattachées ou entités en dessous ; protège de la suppression).
**Raison** : Quentin veut les mêmes tables partout ; ces colonnes servaient dans Arrivées-Départs et sont utiles à toute application.

## Espaces d'équipe par bureau : flow n8n GOUV_Espaces, prêt mais non publié (2026-11-27)
**Décision** : un espace d'équipe Grist (organisation, /o/…) par bureau de la DGOM situé sous une sous-direction, nommé du nom complet de l'entité (ex. DGOM-SDAJI-BCL). Le flow GOUV_Espaces (n8n, deux fois par jour une fois publié) retrouve les espaces par leur nom, crée ceux qui manquent (adresse : nom complet en minuscules), met à jour les membres d'après Arrivées-Départs (propriétaires : administrateurs Grist ; éditeurs : agents du bureau), retire les agents partis ou changés de bureau, ne touche jamais aux personnes ajoutées à la main, et ne supprime ni ne renomme jamais d'espace. Un renommage à part (nœud à remplir, lancé à la main) change le seul nom affiché.
**État** : testé sur le BCL (espace créé, membres posés, second passage sans changement) ; non publié. Avant publication : faire renommer l'espace BSSIOM en DGOM-SDEPDE-BSSIOM (le compte de service doit en être propriétaire), sinon un second espace serait créé.
**Raison** : demande de Quentin ; les dossiers dans un même espace ne suffisaient pas, chaque bureau a son espace et ses membres.

## Référents du Grist au lieu des Administrateurs (2026-11-27)
**Décision** : dans Maintenance › Paramètres, le panneau « Administrateurs » (3 personnes avec tous les droits) devient **« Référents »** (clé `Referents`, jusqu'à 3 courriels). Les référents sont les interlocuteurs du BSSIOM pour ce Grist : seuls eux peuvent faire des demandes au **support Grist** (document Support, alimenté par n8n qui lit les référents de chaque Grist de la liste Grist DGOM). Ils n'ont **aucun droit de plus** sur les données (les droits passent par les entités). La Santé signale un Grist sans référent. Aucun Grist n'utilisait les Administrateurs (Gouvernance, Arrivées-Départs, OPCOM : vides).
**Raison** : demande de Quentin, pour un support inter-Grist réservé aux référents de chaque document.

## Référents en nombre libre ; lien du support sur l'accueil (2026-11-27)
**Décision** : on choisit **autant de référents que voulu** (Maintenance › Paramètres : un menu par référent et un menu vide pour en ajouter ; « — personne — » en retire un). La **page d'accueil** de la norme montre aux seuls référents du Grist un encart « Vous êtes référent de ce Grist » avec le lien du **support Grist DGOM** (paramètre `Lien_support_grist`, sinon l'adresse de la norme). L'accueil sait qui est connecté grâce à la colonne `Est_moi` ; la Maintenance (« Réparer » Utilisateurs) pose sa règle de colonne (`rec.Courriel != user.Email` → pas de lecture) si elle manque.
**Raison** : demandes de Quentin.

## Visites : compter les utilisateurs vraiment actifs (2026-11-27)
**Décision** : nouvelle table normée **Gouv_Visites** (sujet Utilisateurs) : une ligne par personne, avec le nombre d'ouvertures et la date de la dernière. La **page d'accueil** la met à jour (au plus toutes les 6 heures) ; l'adresse se remplit seule (`user.Email`). Règles [Gouvernance] posées par la Maintenance (« Réparer ») : chacun crée, lit et met à jour sa seule ligne, seuls les propriétaires lisent la table ; elle est hors de la matrice des droits et hors du Journal. L'accueil le signale en une phrase. n8n (GOUV_Utilisateur) reporte la dernière ouverture dans le recensement de Gouvernance, qui compte les **internes actifs** (ouverture dans les 30 derniers jours).
**Raison** : demande de Quentin, savoir combien d'agents de la DGOM utilisent vraiment chaque Grist. Donnée personnelle minimale (une date par personne, sans historique) : à inscrire au registre RGPD.

## Garde-fou : la norme ne se construit qu'en propriétaire (2026-11-30)
**Décision** : la console (Maintenance, Droits, Atelier…) refuse toute action de structure ou de métadonnées (tables, colonnes, pages, règles d'accès) à une personne qui n'est pas propriétaire du document, avec un message clair ; les écritures de données ordinaires (ex. répondre au support) restent possibles. Un non-propriétaire qui voit la console a un bandeau : lecture seule, et alerte « le verrou de l'administration n'est pas posé ».
**Raison** : constat sur InfographiesDGOM2 : la norme y avait été posée depuis un compte éditeur ; les tables et pages étaient créées mais Grist avait refusé les règles d'accès (verrou de l'administration, Gouv_Visites) : tout le panneau d'administration était visible des éditeurs.

## Support : notifier les demandes dans Tchap (2026-11-30)
Le BSSIOM doit voir les demandes sans ouvrir Grist. Un flux n8n relève les demandes toutes les 5 minutes (plutôt qu'un
webhook Grist : mêmes nœuds et identifiants que les autres flux, rien de perdu si n8n s'arrête) et les poste dans un salon
Tchap avec le robot DGOM. Une case `Notifie_tchap` garantit un seul envoi par demande ; le message est une formule Grist
(`Message_tchap`) pour qu'on l'ajuste sans toucher au flux. Les jetons Tchap ne sont jamais écrits ailleurs que dans
l'identifiant n8n (ni dans un fichier, ni dans un message).

## Un nom d'entité est unique (2026-11-30)
Deux entités « BSSIOM » (dont une d'essai sous BRC) ont suffi pour que n8n range tout le BSSIOM au mauvais endroit :
les Grist se rapprochent des entités par leur **nom**. Règle : un nom d'entité ne sert qu'une fois dans Gouv_Entites
(les essais se font sur un nom à part, puis se suppriment). Si un doublon existe malgré tout, GOUV_Utilisateur garde
l'entité la plus ancienne et l'écrit dans son résumé (« ATTENTION noms d'entité en double »).

## Visites : seuls les inscrits sont comptés (2026-12-02)
**Décision** : une ouverture n'est notée dans **Gouv_Visites** que pour une personne **inscrite** (présente dans le registre, active, avec une entité ou un rôle : `condInscrit`). Règles [Gouvernance] : propriétaires +RD (lire qui utilise le Grist, retirer une ligne) ; chaque inscrit crée, lit et met à jour sa seule ligne ; tout le reste refusé (`True -CRUD`), y compris un propriétaire absent du registre. L'accueil ne tente l'écriture que pour la ligne « Est moi » active. La Maintenance (« Réparer ») remplace les anciennes règles des visites par les nouvelles.
**Raison** : demande de Quentin : distinguer le nombre de personnes qui ont des droits du nombre de personnes qui utilisent vraiment le Grist, et savoir qui l'utilise ; un visiteur sans droits ne doit pas compter.

## Lignes asservies et colonne Rôle (2026-12-02)
**Décision** : dans `Gouv_Utilisateurs` et `Gouv_Entites`, la case `Ajout_n8n` s'appelle désormais **« Asservi »** (identifiant inchangé). Une ligne asservie est la copie d'une personne ou d'une entité du document maître (Arrivées-Départs), tenue par n8n : il la crée, la modifie, la supprime si le maître le dit. Une ligne non asservie (propre au document) n'est jamais touchée. À la première synchro, une ligne qui a **le même courriel** (le même nom pour une entité) que chez le maître devient asservie. Règles [Intégrité] posées par la Maintenance (« Réparer ») : seul le robot (`@serviceaccounts.invalid`) crée, modifie ou supprime une ligne asservie, **sauf la colonne Rôle**. Nouvelle colonne `Gouv_Utilisateurs.Role` (Rôle, choix multiples) pour des rôles particuliers propres au document : les droits restent donnés par entité dès qu'il y a la colonne `Rattachements`.
**Raison** : retours sur les flux n8n : tous les agents de la DGOM doivent être dans tous les documents gouvernés (base des droits), sans que le document puisse modifier ce qui vient du maître.

## Flux n8n pilotés depuis Gouvernance (2026-12-02)
**Décision** : le nœud Réglages ne connaît plus que Gouvernance. Le document maître et les documents à synchroniser sont choisis dans **Grist DGOM** (colonne `Synchro` : Maître / Asservi). Les espaces d'équipe prennent pour domaine le `Nom_complet` de l'entité (minuscules, sans accent, espaces → tirets). Les référents sont recensés dans Gouvernance, plus dans le document Support.

## Fonction : Chef / Adjoint / Autre (2026-12-07)
**Décision** : la liste fermée Gouv_Utilisateurs.Fonction (et Personnel.Fonction dans Arrivées-Départs) devient **Chef, Adjoint, Autre** (au singulier, précision de Quentin le même jour ; au lieu de Chef de bureau, Adjoint au chef de bureau, Agent). Les règles d'accès lisent `user.Profil.Fonction in ["Chef", "Adjoint"]`. Utilisateurs 3.9. Sur la fiche d'arrivée, **Bureau** devient un menu des bureaux existants (plus de création depuis la fiche) et **Section** une nouvelle colonne en texte libre (Personnel.Section, partie RH).
**Raison** : demande de Quentin, pour des libellés courts identiques partout.

## 07/12/2026 – Liens vers une page Grist : forme /doc/<id>/p/N
Depuis la mise à jour de grist.numerique.gouv.fr, un lien `…/o/<org>/<id>/p/N` (sans nom du document) perd la page et ouvre l'accueil.
Les liens écrits dans le code ou les formules utilisent la forme `…/o/<org>/doc/<id>/p/N` (bouton support des accueils, message Tchap des demandes, courriels d'Arrivées-Départs).

## 07/12/2026 – Arrivées-Départs : liste des grades
La liste des grades est celle des choix de la colonne `Personnel.Grade` (colonne Choix, 19 grades) : pas de table à part.
La fiche propose ces choix (plus les grades déjà saisis) ; la RH peut taper un autre grade. Un propriétaire ajoute un grade à la liste dans les réglages de la colonne.

## 08/12/2026 – Arrivées-Départs : nouvelle fiche du BRC = circuit DGOM
Une nouvelle fiche prend l'entité RH de la personne qui la crée, en remontant son entité jusqu'à une entité d'`Entites_AD` qui a un en-tête : BRC (ou tout bureau DGOM) → DGOM, SMA → SMA, CABMOM → CABMOM.
Avant, une fiche créée au BRC prenait l'entité « BRC », passait en « RH seul » et la RH voyait et remplissait toute la fiche. Désormais : la RH remplit sa partie, transmet, le bureau remplit la sienne ; la fiche entière n'est visible qu'une fois signée (les propriétaires du document voient tout).
La liste « entité » de la fiche d'arrivée ne propose plus que les directions (DGOM, SMA, CABMOM) : choisir BRC remettait la fiche en « RH seul ». Pour la RH du BRC, il n'y a qu'un choix (DGOM) : la liste est cachée.
La liste BUREAU de la fiche est une liste faite maison (pas la liste du navigateur) : chaque sous-direction en gras, cliquable comme affectation, puis ses bureaux décalés ; ensuite les entités rattachées directement à la direction ; ordre alphabétique dans chaque groupe.

## 08/12/2026 – Arrivées-Départs : bannette au style DSFR
La bannette passe en onglets (À compléter et signer, Accès à ouvrir, Comptes à fermer, À valider (RH), Déjà traités), chacun avec son nombre de fiches ; une seule rubrique affichée à la fois.
Recherche (nom, bureau, grade, fonction) dans l'onglet affiché. Fiches en cartes compactes sur 3 colonnes (texte 14 px), 21 affichées puis « Afficher plus » ; une fiche ouverte prend toute la largeur. Chaque carte : nom, grade et fonction, bureau en étiquette, badge d'échéance (en retard en rouge, dans les 7 jours en orange).

## 08/12/2026 – Arrivées-Départs : cases remplies d'office
- La liste « DGOM xxx CB et CBA » suit la fonction : cochée d'office quand la fonction passe à Chef ou Adjoint, décochée sinon ; sa case n'est plus modifiable à la main (tant que l'arrivée n'est pas signée).
- Compte de messagerie, droits standards d'accès aux dossiers et accès internet (ORION) sont à « Oui » par défaut sur toute nouvelle fiche d'arrivée (valeur par défaut des colonnes Arrivee.Compte_messagerie, Droits_standards, Orion) ; ils restent modifiables.
- Signature des fiches (arrivée et départ) : « Signé le JJ/MM/AAAA par NOM Prénom », puis « en tant que chef du bureau X » ou « en tant qu'adjoint du bureau X » (« de la sous-direction X » si l'entité du signataire a des bureaux ; « pour le service X » pour la RH de SMA ou CABMOM). Calculé au moment de la signature (colonnes Arrivee_signataire / Arrivee_qualite, Depart_signataire / Depart_qualite) d'après la page Utilisateurs.
- Cases rouges corrigées (08/12/2026) : les choix de Personnel.Etat_arrivee (En préparation, Signée, Envoyée, Installé, Validée) et Etat_depart (En préparation, Signé, Envoyé) couvrent tous les états calculés, en couleur ; Arrivee.Taches_RH_faites et Depart.Taches_RH_depart_faites ont la liste de leurs tickets ; grade de test « ee » vidé.
- Signer envoie la fiche (08/12/2026) : un seul bouton « Signer et envoyer la fiche d'arrivée / de départ » ; la fiche est signée puis aussitôt envoyée à la RH et au BSSIOM (deux écritures, les règles d'accès n'autorisant l'envoi que d'une fiche déjà signée). Après l'envoi, seul un propriétaire peut retirer la signature.
- Ticket SETNA à copier-coller (08/12/2026) : pas d'API SETNA. Un seul ticket par fiche, qui regroupe toutes les demandes. Dans la Bannette, onglet « À valider (RH) » : lien vers « Nouveau ticket », « 📋 Copier le titre », « 📋 Copier la description » (modèle SETNA : n° de bureau = pièce, n° CTI, description détaillée de l'agent, liste des demandes, autre description), puis un bouton « Ticket SETNA fait » qui passe toutes les demandes à « Fait » (annulable). Plus de cochage ligne par ligne. Le BSSIOM ne voit que ce qu'il ouvre (ORION, MAARCH) : plus de listes ni de boîtes dans sa bannette.
- Qui a fait quoi (08/12/2026) : chaque étape enregistre la personne et la date (colonnes à déclencheur Arrivee.Ouverture_bssiom_par/_le, Setna_par/_le ; Depart.Fermeture_bssiom_par/_le, Setna_depart_par/_le ; validations déjà dans Personnel) et une phrase unique « Ouvert / Fermé / Ticket SETNA fait / Validée par NOM Prénom, rôle du bureau X, le JJ/MM/AAAA » (colonnes *_mention). Affichée dans la Bannette (RH et BSSIOM) et en bas de la fiche, sous la signature. Les étapes faites avant le 08/12/2026 n'ont pas de nom enregistré.
- Partage RH / bureau (08/12/2026) : dans « Affectation prévue au ministère », la RH ne remplit que le BUREAU ; section, fonction, pièce (et administrateur Grist pour le BSSIOM) sont remplis par le bureau métier, comme les « Équipements à prévoir ». Règles d'accès alignées : Section avec Fonction et Pièce (ressource 47), Mobilier, Clefs, Autres_equipements, Autres_preciser avec la téléphonie (ressource 60). La création de poste reste à la RH.
- Correctif (08/12/2026) : depuis que messagerie, droits standards et ORION sont à Oui d'office, la création d'une fiche par un non-propriétaire (ex. chef du BRC) échouait : la règle d'accès Arrivee #114 refusait toute section d'arrivée créée non vide. Ces trois cases sont retirées de la règle ; les autres demandes restent interdites à la création.
- Nettoyage des tests (08/12/2026) : fiches TEST FLB, Test BRC, FLBTest Deux, test 6 moi, Bill Boule, « tt » supprimées avec leurs sections Arrivee/Depart (et une section Arrivee sans agent). Restent Lemire, Ballu, Bouthier, Parrain, Sidik Meite. Les comptes de test flbtest.deux@… et pp@pp.com sont tenus par n8n (Ajout_n8n)  : supprimés par la synchronisation n8n (vérifié : plus rien dans Gouv_Utilisateurs d’AD et de Gouvernance, ni dans Grist_Acces).
- Bannette et signature (08/12/2026) :
  - la fiche dépliée ne se replie plus après un clic (le curseur de Grist sur la ligne « nouvelle » déclenchait onNewRecord ; ignoré dans la Bannette) ;
  - chaque carte montre « Sous-direction › BUREAU » et la fonction en pastille de couleur (Chef bleu foncé, Adjoint bleu clair, autre orangé) ;
  - le chef ou l'adjoint du bureau (et la RH qui signe pour SMA/CABMOM) retire sa signature à tout moment, même après l'envoi, pour mettre la fiche à jour : la fiche redevient « non envoyée » ; règles 415 à 418 sans la condition « pas encore envoyée », règles 458 à 461 qui autorisent à remettre « envoyée » à faux en même temps ;
  - chef ou adjoint : MAARCH coché d'office (comme la liste CB et CBA), mention « à ajouter dans la boucle de signataires Maarch » sur la fiche et dans la bannette du BSSIOM.
- Départ d'un chef ou d'un adjoint (08/12/2026) : « à retirer de la boucle de signataires Maarch », à côté de la fermeture du compte Maarch sur la fiche de départ et dans la bannette du BSSIOM (Comptes à fermer).
- Rôles et « Déjà traités » (08/12/2026) :
  - un seul format pour les rôles, partout : pastille claire en gras, Chef bleu (#E3E3FD / #000091), Adjoint vert (#B8FEC9 / #18753C), Autre gris (#EEEEEE / #3A3A3A) ; mêmes couleurs dans la colonne Fonction de Personnel et de Gouv_Utilisateurs (AD et Gouvernance) et sur les cartes de la Bannette ;
  - l'onglet « Déjà traités » du BSSIOM ne garde que ce qu'il a coché ces 7 derniers jours (constante JOURS_ERREUR), comptés depuis le jour où il a coché (Personnel.Ouvert_bssiom_le, Ferme_bssiom_le) : passé ce délai, la fiche n'y est plus et ne se décoche plus depuis la Bannette.

## 10/12/2026 – Arrivées-Départs : plus de table Entites_AD
**Décision** : la table `Entites_AD` est supprimée ; AD n'utilise que `Gouv_Entites`, qui reste identique à la norme (aucune colonne ajoutée). Les réglages se déduisent de l'arbre des entités et des entités RH (BRC, SMA, CABMOM : n° 4, 2, 3, comme dans les règles d'accès) :
- entité d'une nouvelle fiche = la direction de la personne qui la crée (`Gouv_Utilisateurs.Direction`) ;
- en-tête des fiches (`Personnel.Emetteur`) = chemin de l'entité RH de la direction : DGOM/BRC, SMA, CABMOM ;
- la RH signe elle-même (`Signe_par_RH`) quand la direction est elle-même l'entité RH (SMA, CABMOM) ;
- `Personnel.Etape` = « RH seul » dans ce cas ou pour un agent affecté au BRC (plus de nom « BRC » écrit en dur).
Les courriels de secrétariat qu'elle contenait (CABDG, SDAJI, SDEPDE, SDPEEDD, SDPISA) ne servaient à rien dans le document : supprimés. Valeurs vérifiées identiques avant et après sur toutes les fiches et sur des fiches d'essai SMA, CABMOM, BRC et BCL.

## 10/12/2026 – Arrivées-Départs : règles d'accès corrigées après tests de tous les rôles
**Décision** : corrections faites après avoir joué chaque rôle « en tant que » (RH BRC et SMA, chef et adjoint, BSSIOM) sur des fiches de test, puis vérifiées de la même façon (sauvegarde des règles d'avant : arrivees-departs-widgets/sauvegardes/acl-avant-correctifs-2026-12-10.json) :
- le BSSIOM voit les fiches **envoyées** de toutes les directions et y coche ORION, MAARCH, « fait » et « comptes fermés » (règles 20, 112, 113, 170, 171, 100, 382, 158) : avant, les arrivées du SMA et du CABMOM restaient « Envoyée » faute de BSSIOM pour les ouvrir ;
- retirer une signature annule l'envoi en même temps : plus de fiche « envoyée mais non signée » (règles 90, 415, 416, 148, 417, 418) ;
- la RH ne transmet au bureau qu'une fiche avec un courriel, et un courriel unique (règle 234) ;
- la partie RH (identité, bureau, création de poste, observations) est fermée dès la transmission au bureau ; le courriel reste modifiable jusqu'au départ (règles 4, 442, 376, 108) ;
- la RH ne crée plus d'entités (menu BUREAU fermé) (règles 436, 299 : lecture seule) ;
- règle 443 supprimée : elle laissait le BSSIOM changer le bureau de n'importe quel agent (choix d'équipe BSSIOM SI / Astrolab, équipes disparues).

## 10/12/2026 – Arrivées-Départs : liste de diffusion tenue par le BSSIOM, boutons en couleur
**Décision** : tout le BSSIOM (administrateurs Grist ou non) tient la liste de diffusion depuis sa bannette : deux onglets, « Ajouts à la liste de diffusion » (arrivées **validées par la RH**) et « Retraits de la liste de diffusion » (départs validés, agent parti). Chaque carte : nom, courriel (bouton copier), bureau, date et une case « Ajouté à la liste » / « Retiré de la liste » ; ce qui est coché reste 7 jours pour corriger une erreur.
- Colonnes Personnel.**Liste_ajoutee_le** et **Liste_retiree_le** (date où la case a été cochée ; vide = à faire).
- Règles : le BSSIOM (`14 in user.Profil.Rattachements`) entre dans le document (règle 269, documentation 406), lit les agents validés ou partis (règle 20) et ne modifie que ces deux colonnes (règles 462, 463) ; règle 21 ouverte au BSSIOM sur une fiche envoyée ; VueAdmin et VuePilotage fermées aux autres non-propriétaires (règles 464, 465), pour qu'un agent du BSSIOM non administrateur ne voie que l'Accueil, la Documentation et la Bannette. Sauvegarde : arrivees-departs-widgets/sauvegardes/acl-avant-liste-diffusion-2026-12-10.json.
- Cases du BSSIOM (ORION, MAARCH, comptes fermés, liste) : un même petit bouton encadré, vert pâle une fois coché.
- Barre de la fiche : « Nouvelle fiche d'arrivée » en bleu, « Supprimer la fiche » en rouge, « Signer » et « Envoyer » en vert.

## 10/12/2026 – Arrivées-Départs : plus de section en double quand deux personnes remplissent la même fiche
**Constat** : deux propriétaires remplissant en même temps une fiche dont la section (arrivée ou départ) n'existait pas encore créaient chacun la leur ; chacun ne voyait que la sienne, puis la plus ancienne seule restait affichée. La règle anti-doublon venait après « les propriétaires peuvent tout faire ».
**Décision** : règles 466 (Arrivee) et 467 (Depart) `newRec.Doublon → -C`, placées avant le droit des propriétaires ; le widget, si sa création est refusée pour cette raison, relit la fiche et écrit dans la section existante. Sauvegarde : arrivees-departs-widgets/sauvegardes/acl-avant-anti-doublon-2026-12-10.json.

## 11/12/2026 – Arrivées-Départs : la RH ne voit que le bureau dans « Affectation prévue au ministère »
**Décision** : tant que la fiche d'arrivée n'est pas signée et envoyée, la RH (BRC, SMA, CABMOM) ne voit, dans ce bloc, que la ligne BUREAU ; section, fonction, pièce et administrateur Grist relèvent du bureau métier et apparaissent pour tous une fois la fiche signée. Inchangé quand la RH remplit tout (étape « RH seul »).

## 11/12/2026 – Arrivées-Départs : ticket SETNA complet, CASPER à part, courriel proposé, annonce d'arrivée, HESPERIS au BSSIOM
- **Ticket SETNA** (Arrivee.Taches_RH) : ajoute les équipements à prévoir (mobilier, clefs, autres), le matériel (poste à installer, transfert de numéro, VOIX, NOEMI) et préfixe le réseau local.
- **CASPER hors SETNA** : compte créé (ou retiré au départ) par la RH référente CASPER ou par courriel à casper@outre-mer.gouv.fr ; bloc à part avec courriel prérempli et « À faire / Fait » (clé casper de Taches_RH_faites), toujours exigé avant validation.
- **Courriel** de l'agent proposé d'après le prénom et le nom (prenom.nom@outre-mer.gouv.fr, sans accents, espaces → tiret), tant qu'il n'a pas été changé à la main.
- **Courriel d'annonce de l'arrivée** (modèle BRC) dans la validation RH : destinataires, copie, objet et texte préremplis ; n° du ticket SETNA à compléter. Pas de colonne ajoutée.
- **HESPERIS** ouvert par le BSSIOM avec ORION et MAARCH : colonne Arrivee.Hesperis_ouvert, Ouvertures_restantes, ressource 63 et règle 114 ; retiré du ticket SETNA. Valeurs d'avant : arrivees-departs-widgets/sauvegardes/acl-avant-hesperis-2026-12-11.txt et taches-rh-formules-avant-2026-12-11.txt.

## 11/12/2026 – Arrivées-Départs : un chef ou adjoint administrateur Grist voit le pilotage et l'administration
**Constat** : le chef du BSSIOM (propriétaire du document) ne voyait ni le pilotage ni les utilisateurs : les règles « Chef / Adjoint → pages cachées » passaient avant « Administrateur Grist → lecture ».
**Décision** : règles 394 (VuePilotage) et 372 (VueAdmin) déplacées avant les règles chef/adjoint (positions 0,01953 et 0,01481 ; avant : 0,02778 et 0,01533). Un chef non administrateur garde la vue réduite. Pour lui, la case « Administrateur Grist » se coche sur sa fiche Personnel d’Arrivées-Départs (recopiée par n8n dans les Utilisateurs de chaque Grist).

## 11/12/2026 – Arrivées-Départs : ticket SETNA rangé par nature, CASPER en un clic
- Ticket d'arrivée en trois groupes : « À prévoir pour le poste de travail » (mobilier, clefs, autres), « Matériel et téléphonie à fournir », « Accès à ouvrir » ; libellés reformulés (Taches_RH) ; plus de ligne « Fonction : Autre » ni d'« Autre Description » (le ticket SETNA porte déjà son demandeur). Titre : « installation du poste de travail et ouverture des accès ».
- « Écrire à CASPER » ouvre le courriel prérempli ET passe la demande à « Fait » ; plus de bouton copier.
- « Ticket SETNA fait » ouvre le courriel d'annonce de l'arrivée (n° de ticket à compléter).

## 11/12/2026 – Arrivées-Départs : fermeture HESPERIS au départ par le BSSIOM
Colonne Depart.Fermeture_hesperis (« Fermeture de la ligne mobile HESPERIS »), cochée d'office si HESPERIS avait été demandé ou ouvert à l'arrivée ; ligne sur la fiche de départ (DGOM/BSSIOM) et dans « Comptes à fermer » (case BSSIOM « ORION, Maarch et HESPERIS fermés »). Règles : ressource 65 et règle 172. Valeurs d'avant : sauvegardes/acl-avant-hesperis-2026-12-11.txt.

## 11/12/2026 – Arrivées-Départs : les administrateurs Grist ajoutent des utilisateurs à la main
Règle 313 (Gouv_Utilisateurs, `user.Profil.Administrateur_Grist`) passée de lecture seule à +CRUD : ils ajoutent, corrigent et suppriment les utilisateurs saisis à la main (case « Asservi » décochée : prestataires, comptes particuliers). Les lignes asservies restent réservées au robot n8n (règles 448 à 450). n8n ne touche jamais une ligne non asservie sans fiche ; une ligne manuelle dont le courriel a une fiche Personnel devient asservie. Testé : ajout, modification, suppression OK ; création d'une ligne asservie refusée.

## 11/12/2026 – Arrivées-Départs : VOIX, CHORUS et DIALOGUE hors du ticket SETNA (pour l'instant)
Le choix reste affiché sur la fiche, mais n'entre plus dans Arrivee.Taches_RH (ni leur retrait dans Depart.Taches_RH_depart). La bannette RH le signale sous le ticket.

## 11/12/2026 – Arrivées-Départs : audit complet
Structure saine (aucune formule en erreur, aucune référence cassée, aucune règle vers une colonne disparue ; widgets en ligne = dépôt). Circuit testé de bout en bout avec des comptes temporaires (RH, chef de bureau, BSSIOM admin et non admin), supprimés ensuite. Corrigé : Personnel.Etat_arrivee n'attendait que ORION et MAARCH ; une arrivée avec seulement HESPERIS passait « Installé » sans le BSSIOM et sortait de sa bannette. HESPERIS ajouté à la condition.
Suites de l'audit (11/12/2026) :
- Tickets SETNA verrouillés : la RH ne peut plus cocher ou décocher une fois l'arrivée validée (règle 428, via la colonne relais Arrivee.Validee_RH : une règle d'accès ne lit pas une fiche à travers une référence), ni au départ une fois la fiche verrouillée (règle 431, Depart.Verrou_signature). Testé : cocher et décocher avant validation OK, décocher après validation refusé.
- 12 règles d'accès en double supprimées (identiques à une règle placée avant : aucun effet sur les droits). Testé : un chef de bureau lit toujours le référentiel sans pouvoir le modifier.

## 11/12/2026 – Arrivées-Départs : VOIX, CHORUS, DIALOGUE et CASPER retirés de la fiche
- VOIX, CHORUS et DIALOGUE : colonnes Arrivee.Voix, Chorus, Dialogue et Depart.Rendu_voix supprimées, ainsi que leurs mentions dans les règles d'accès, les tickets SETNA et le widget (seule valeur perdue : un VOIX à Oui).
- CASPER : le compte est créé automatiquement pour tous (sauf les stagiaires de moins de 2 mois) : plus de question sur la fiche, plus de demande ni de bouton « Écrire à CASPER », plus de tâche bloquant la validation. Colonne Arrivee.Casper supprimée. La carte CASPER reste dans le matériel à rendre au départ.
