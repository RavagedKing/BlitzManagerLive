# Patch note - Blitz Manager

Les versions sont numérotées v0.x : toute la phase actuelle est l'Alpha. Quand une version satisfera pleinement son créateur, elle deviendra la Bêta (tests, petits changements), puis viendra la v1.0.

Catégories, toujours dans cet ordre : Gameplay, Équilibrage, Interface, Contenu, Technique, Correctifs.

English version: [patchnoteEN.md](patchnoteEN.md)

---

## v0.51 - Arbre de progression

### Gameplay
- Arbre de progression : chaque joueur gagne un point aux niveaux 12, 16, 20, 24 et 28 et le place dans sa fiche (onglet Potentiel), ou le laisse en Auto.
- Trois branches de trois rangs : Maîtrise (passive plus forte, puis une seconde passive), Techniques (moins chères, un emploi de plus, plus d'effet) et Endurance (moins de fatigue, plus de malus de caractère, sang-froid sous 10 HP). Le dernier rang ne se prend que dans une branche.
- Les clubs adverses et ton mode Automatique décident désormais à chaque action : une décision sur deux en D3 et en Semi-Pro, sept sur dix en D2, toutes en D1 et en Élite.
- Les techniques se choisissent seules pour tous les joueurs qui y ont droit, ton club compris ; l'IA et l'Automatique les emploient aussi.

### Équilibrage
- Seuils de décision de l'IA réglés pour garder les repères de la ligue (buts, victoires à domicile, favoris en bas de tableau).

### Interface
- Rubrique Arbre dans l'onglet Potentiel de la fiche, et rubrique Arbre dans les Règles.

### Technique
- Tes parties continuent : l'arbre d'un joueur est en Auto tant que tu n'y touches pas.
- Taille du fichier : 852 Ko (+ 10 Ko). Simulation à peu près aussi rapide.

### Correctifs
- Entraîneur : le tableau des compositions jouées ne s'affiche plus en jaune, et tient à 390 px.

## v0.50 - Nouvelle adresse

### Technique
- Le jeu change d'adresse : https://ravagedking.github.io/BlitzManagerLive/ ; l'ancienne adresse ne répond plus.
- Dans le même navigateur, tes parties, tes réglages et ton journal sont repris tout seuls au premier lancement ; rien n'est effacé.
- Les fichiers exportés s'appellent désormais BlitzManager-... ; tes anciens fichiers d'export s'importent toujours.
- Taille du fichier inchangée : 842 Ko. Simulation aussi rapide qu'avant.

## v0.49 - Passives et caractères

### Gameplay
- Chaque joueur assez fort (stat de la passive à 70 ou plus) a une passive : Réflexes, Tacle sûr, Placement, Vision, Sang-froid, Équilibre, Souffle ou Récupération. Elle est choisie pour lui, ou par toi dans sa fiche (retour à Auto possible).
- Environ un joueur sur trois a un trait de caractère qui joue selon le moment du match : Explosif, Finisseur, Roc, Meneur, Nerveux, Décisif, Chasseur ou Perso.
- Chaque race a sa technique : Passe millimétrée, Bélier, Tir arqué, Glissade et Relance, en plus des six techniques existantes.
- Passives et caractères jouent dans tous les matchs, pour tous les clubs, mode Automatique compris.

### Équilibrage
- Aucune passive ni technique ne domine : écarts de quelques points au plus sur des milliers de matchs simulés ; la ligue garde ses repères (buts, victoires à domicile, favoris).

### Interface
- Fiche du joueur : rubrique Passive compacte ; puce de caractère dans l'Effectif ; infobulles et Règles (Passives, Caractère, techniques de race) mises à jour.

### Technique
- Taille du fichier : 842 Ko (+ 9 Ko). Simulation à peine plus lente qu'avant (+ 3 %).
- Les anciennes sauvegardes se chargent sans changement.

## v0.48 - Finitions, suite

### Interface
- Avec les effets glass, la barre du bas est désormais opaque, comme celle du haut : le texte ne se devine plus dessous quand la page défile.
- Règles › Stade et finances tient désormais dans un petit écran de téléphone, sans défilement horizontal.

### Technique
- Taille du fichier inchangée : 832 Ko.

### Correctifs
- Le journal en français liste à nouveau les joueurs entraînés après « Entraînement : ».
- Plus d'erreur d'icône dans la console du navigateur.

## v0.47 - Finitions

### Interface
- Avec les effets glass, la barre du haut est désormais opaque : le texte ne se devine plus dessous quand la page défile.

### Technique
- La police du jeu est réparée pour Firefox : plus d'avertissement de police dans la console.
- Taille du fichier inchangée : 832 Ko.

## v0.46 - Match interactif, troisième étape : les techniques

### Gameplay
- Six techniques arrivent, une par famille : Frappe puissante (tir), Passe tendue (passe), Crochet (dribble), Charge (tacle), Anticipation (interception), Parade (gardien).
- Chaque joueur en équipe deux au plus, de familles différentes, si son poste le permet et si la stat liée vaut au moins 50.
- En Assisté et en Manuel, une technique s'ajoute à un choix (par exemple « Tirer + Frappe puissante ») : elle coûte des HP et sert 3 fois par match au plus pour chaque joueur ; elle n'est proposée que s'il reste assez de HP.
- Après une passe adverse réussie, ton défenseur (le marqueur du porteur, sinon le plus proche) choisit : Intercepter, Couvrir ou Laisser jouer.
- En Assisté, le conseil peut proposer une technique quand le joueur a encore au moins la moitié de ses HP.
- Les clubs adverses, la simulation rapide, l'entraînement et le Défi restent en Automatique, sans technique.

### Interface
- Page Match, avant le coup d'envoi : section « Techniques » repliable sous le Comparatif, une ligne par joueur.
- Fiche du joueur dans Effectif : rubrique « Techniques » au-dessus du Programme individuel.
- Infobulle de chaque technique : effet, coût en HP et stat demandée.
- Panneau de décision : choix avec technique et choix de ton défenseur après une passe adverse.
- Les Règles du jeu décrivent les techniques.

### Technique
- Les techniques équipées sont gardées dans la sauvegarde ; les anciennes sauvegardes se chargent sans changement.
- Fichier un peu plus lourd : 832 Ko au lieu de 825 Ko.

## v0.45 - Match interactif, deuxième étape

### Gameplay
- En Assisté et en Manuel, le direct s'arrête aussi après chaque passe réussie de ton club : ton receveur peut Passer (deux passes au plus), Tirer ou Temporiser.
- Face à un tir adverse, ton gardien peut plonger à gauche, rester au centre ou plonger à droite ; le côté du tir dépend du couloir du tireur, et le bon côté aide l'arrêt.
- Consignes pendant le match : un schéma de passes (Équilibré, Vers l'attaque, Jeu court) et jusqu'à deux marquages individuels. Le marqueur ne joue que contre son joueur et perd 3 HP par phase.
- À la mi-temps et à la phase 27, le jeu propose de remplacer un titulaire à bout de forces par un remplaçant aussi efficace à son poste ; tu valides ou tu refuses.
- Chaque nouveau choix affiche sa chance estimée ; en Assisté, le conseil est présélectionné.
- Les clubs adverses, la simulation rapide, l'entraînement et le Défi restent en Automatique ; en Automatique, les consignes n'ont aucun effet.

### Interface
- Panneau de décision étendu au receveur et au gardien.
- Bouton « Consignes » sous le panneau de décision, replié par défaut à chaque match.
- Panneau « Remplacements conseillés » avec Valider et Refuser ; le remplacement au choix reste possible.
- Les Règles du jeu décrivent le match interactif.

### Technique
- Fichier un peu plus lourd : 825 Ko au lieu de 817 Ko.

### Correctifs
- En Assisté, le focus se place bien sur le choix conseillé, aussi pour les choix du porteur et du défenseur.

## v0.44 - Contrôle du match

### Gameplay
- Trois modes de contrôle du match : Automatique (le moteur joue tout, comme avant), Assisté (le jeu conseille, tu valides) et Manuel (tu choisis).
- En Assisté et en Manuel, le direct s'arrête à chaque phase où ton club attaque ou défend. En attaque, ton porteur peut Dribbler, Passer, Tirer ou Temporiser ; en défense, ton défenseur peut Tacler, Intercepter ou Couvrir.
- Chaque choix affiche sa chance de réussite estimée ; en Assisté, le choix conseillé est présélectionné et un appui suffit pour le valider.
- Les clubs adverses, la simulation rapide, l'entraînement et le Défi restent en Automatique.

### Interface
- Le mode se règle dans Options (ligne « Contrôle du match ») ou directement pendant le match, avec trois boutons sous les commandes du direct.
- Panneau de décision sous les commandes du direct ; « Aller à la fin » pendant un choix joue le conseil, puis termine le match.
- Le journal des duels et le fil signalent un tacle non engagé et un club qui temporise ; les Règles du jeu décrivent le contrôle du match.

### Technique
- Politique de sécurité du contenu ajoutée au fichier : il ne peut charger aucune ressource extérieure ni rien envoyer.
- Fichier un peu plus lourd : 817 Ko au lieu de 811 Ko.

### Correctifs
- Un import qui a pu être lu mais pas enregistré par le navigateur ne s'annonce plus comme réussi.

---

## v0.43 - Trois emplacements de sauvegarde

### Gameplay
- Jusqu'à trois carrières Manager indépendantes, chacune dans son emplacement : jouer dans l'une ne change rien aux deux autres.
- Ta partie en cours est reprise telle quelle dans l'emplacement 1.

### Interface
- Nouvel écran titre : les trois emplacements côte à côte sur ordinateur, l'un sous l'autre sur téléphone, chacun résumé (club, division, saison) avec son bouton Continuer ou Nouvelle Partie.
- Menu par emplacement : copier vers un autre emplacement, exporter, copier ou coller la sauvegarde, importer, effacer ; une confirmation est demandée avant d'écraser un emplacement plein.
- L'import d'une sauvegarde se fait désormais depuis l'écran titre, en choisissant l'emplacement ; Options › Données garde l'export de la partie en cours.
- Bloc « Carrière Joueur » grisé : bientôt disponible.

### Technique
- Message si le navigateur ne peut plus enregistrer (stockage plein), au lieu d'un échec silencieux.
- Fichier un peu plus lourd : 811 Ko au lieu de 806 Ko.

---

## v0.42 - Monde vivant, deuxième partie

### Gameplay
- Certains événements te demandent de trancher : une carte « À décider » apparaît sur l'Accueil, avec Oui ou Non ; sans réponse, c'est Non au match suivant.
- Des clubs adverses font des offres pour tes meilleurs joueurs ; si tu refuses, le joueur peut revenir à la charge quelques journées plus tard.
- Les effectifs des clubs adverses varient de 12 à 14 joueurs selon leurs supporters.
- Des carrières s'allongent d'une saison ou s'arrêtent plus tôt après une blessure grave ; les grandes carrières des clubs adverses ont leur ligne de fin dans le Journal.

### Interface
- Carte « À décider » sur l'Accueil.
- Onglet Histoire sur la fiche d'un club adverse : titres, entraîneur, records.

### Contenu
- Règles « Monde vivant » complétées et Tutoriel « Monde vivant » enrichi.

### Technique
- Fichier un peu plus lourd : 806 Ko au lieu de 796 Ko.

---

## v0.41 - Nouvelle police, fichier allégé

### Interface
- Nouvelle police de texte, Chakra Petch (police libre), à la place de Square 721 ; certaines pages changent légèrement de hauteur, de quelques pixels, surtout sur téléphone.
- Les chiffres et valeurs en police à chasse fixe (en-tête, notes des joueurs, heures du bilan) s'affichent un peu plus gras.

### Technique
- Le jeu n'embarque plus que les caractères qu'il affiche : fichier allégé d'environ 48 Ko (796 Ko au lieu de 845 Ko).

---

## v0.40 - Monde vivant

### Gameplay
- Des événements surviennent au fil de la saison, avec au plus un gros effet par saison.
- Des rivalités naissent avec les clubs que tu affrontes ; contre un rival, le match devient un derby (billetterie et supporters en hausse).
- Les clubs adverses ont leur propre entraîneur, qui peut être renvoyé après de mauvaises saisons, et leur propre popularité.

### Interface
- Étiquette Derby sur l'Accueil et avant le match ; alerte pour un gros événement.
- Nouvelle catégorie Monde dans le Journal ; entraîneur, supporters et étiquette Rival sur la fiche d'un club adverse ; panneau Rivalités dans Club.

### Contenu
- Section « Monde vivant » dans les Règles et entrée « Monde vivant » dans le Tutoriel.

### Correctifs
- Les lignes du Journal s'affichent bien dans la langue choisie, même si elles ont été écrites dans l'autre.
- « Jeunes −2 » s'écrit avec un vrai signe moins.

---

## v0.39 - Tutoriel et Règles réécrites

### Interface
- Les Règles s'ouvrent sur un nouvel onglet Tutoriel, qui regroupe tous les tutoriels en 5 catégories.
- Le bouton « Règles du jeu » d'un tutoriel ouvre directement sa catégorie.
- Après le renvoi du recruteur, la spécialité gardée est marquée et l'aide propose de la réembaucher.

### Contenu
- Règles du jeu relues et corrigées, en français et en anglais.
- Quatre nouveaux tutoriels : spécialité d'entraîneur, seconde spécialité, mort subite, écart de 7 buts.

### Correctifs
- Après un renommage du club, le Palmarès et la victoire en tournoi du Journal affichent le nouveau nom.
- Les objectifs de sponsor parlent de mort subite au lieu de prolongations.

---

## v0.38 - Recruteur et formation sur mesure

### Gameplay
- Un recruteur peut être embauché au centre de formation, avec une spécialité au choix : Découverte (un espoir de plus par saison), Évaluation (potentiel exact des espoirs) ou Révélation (profil de progression visible avant l'intégration).
- Le recruteur coûte un entretien par journée tant qu'il est embauché ; sa spécialité se change en fin de saison.
- Nouveau parcours de formation « Personnalisé » : tu choisis les 2 stats que l'espoir travaille.

### Interface
- Club › Formation montre le recruteur, sa demande pour la saison suivante, son coût, et le choix des 2 stats.

### Contenu
- Règles du jeu mises à jour (Stade et finances), en français et en anglais.

---

## v0.37 - Formation et effectif

### Gameplay
- Plus de limite de 14 joueurs : garde autant de joueurs que tu veux (plafond technique à 40). Sur-recruter reste possible, mais les salaires peuvent ruiner le club.
- Centre de formation (Club › Formation) : débloque-le puis améliore-le sur 3 niveaux. Des espoirs de 15 ans arrivent chaque saison et rejoignent l'effectif à 18 ans si tu leur as fait signer un précontrat.
- Choisis le parcours de chaque espoir (Poste, Physique ou Technique) et paie une formation renforcée pour qu'il progresse plus vite. Son potentiel exact et son profil restent cachés jusqu'à ses 18 ans.
- Les joueurs déclinent et prennent leur retraite plus ou moins tard selon leur profil de progression (retraite entre 35 et 40 ans).
- Avec un centre de formation, un joueur qui part à la retraite n'est plus remplacé gratuitement.

### Interface
- Indicateur de la part des recettes qui part en salaires dans Finances et Effectif (orange à 85 %, rouge à 100 %), et estimation après signature dans chaque fenêtre d'achat.
- « Afficher plus » dans l'Effectif au-delà de 14 joueurs ; l'onglet Potentiel montre les âges de déclin et de retraite du joueur.

### Contenu
- Nouveau tutoriel pour le centre de formation ; Règles du jeu mises à jour.

### Correctifs
- La trajectoire du tir ne déborde plus sur l'action suivante en vitesse ×4.
- L'aide de l'option « Animations du match » précise qu'elle coupe aussi les bulles et la Sphère de la Tactique.

---

## v0.36 - Un match plus vivant

### Gameplay
- Pauses décisives : le direct ralentit après un but, un arrêt ou un tir manqué, et se met en pause à la fin d'un match serré et avant la mort subite (2 fois au plus), pour donner une consigne ou remplacer.

### Interface
- Foule dans les tribunes : le remplissage suit la popularité de ton club, les visiteurs ont leur secteur, la foule réagit aux buts ; le public s'affiche pendant les matchs à domicile.
- Chronomètre qui s'écoule en continu, en grands chiffres.
- Animations plus fluides : les joueurs arrivent avant l'action suivante même en vitesse ×2 et ×4, porteur mis en évidence, trajectoire du tir, but qui clignote.
- Options › Affichage : « Animations du match » et « Pauses décisives » (activables et désactivables).

### Contenu
- 10 nouveaux tutoriels à la première apparition d'une mécanique (mercato de mi-saison, fin de contrats, inscription au tournoi, blessure, points de talent, budget négatif, mi-temps, joueur épuisé, match d'entraînement, défis) ; en match, ils s'affichent seulement à la pause.

### Correctifs
- Club › Finances ne déborde plus sur les écrans moyens.
- Le Journal de l'Accueil affiche le texte entier des entrées sur mobile.

---

## v0.35 - Présentation du match (I)

### Interface
- Plein écran du match sur mobile, en portrait (bouton ⤢) comme en paysage, avec un bloc repliable « Ton équipe » (PV et remplacements).
- L'Accueil montre le journal des 3 dernières journées, dans une zone qui défile.
- Les tournois s'affichent en arbre, lisible aussi sur téléphone.
- La fiche d'un joueur a un bloc « Au poste » : arrêts et clean sheets pour les gardiens, tacles et interceptions pour les défenseurs, passes et interceptions pour les milieux, buts et passes décisives pour les attaquants, en saison et en carrière.

---

## v0.34 - Légendes par code

### Gameplay
- 11 nouveaux codes « …LEGEND » : chacun donne une Légende de classe S+ à ton club, une fois par code et par partie.
- 3 Légendes reçues au plus par partie, 1 seule active à la fois. Les autres attendent en réserve (3 au plus) et ne vieillissent pas.
- Sa puissance est bridée selon ta division (plus haute en Élite, plus basse en Semi-Pro).
- Elle touche le salaire maximal de la division, ne peut pas être vendue ni laissée partir, joue les défis et prend sa retraite à 35 ans.

### Interface
- Options › Codes : réception des Légendes, compteur « Légendes reçues », indice corrigé.
- Effectif : bloc « Légendes en réserve » avec bouton Activer.
- Fiche joueur : bouton « Mettre en réserve » et mention du plafond. Section Légendes ajoutée aux Règles du jeu.

### Correctifs
- Un club issu d'une ancienne sauvegarde avec un nom ou un code en double peut de nouveau être renommé.

---

## v0.33 - Créer son club

### Gameplay
- Nouvelle partie en 5 étapes : Parcours, Entraîneur, Mode, Club, Personnalisation.
- Nouveau mode Créer : tu inventes ton club, il remplace le plus faible de la ligue. Trois orientations d'effectif au choix : Équilibré, Jeunes, Expérimentés, relance de l'effectif illimitée, le code et le nom d'un club doivent être uniques.
- La seconde spécialité de l'entraîneur peut être retirée gratuitement ; en choisir une autre coûte 5 000 gils.

### Interface
- Page de création avec aperçu de la force et de l'âge moyen.
- Retour arrière sans perte pendant la création.
- Les chiffres de la seconde spécialité (Préparateur physique, Coach Star) sont affichés.

### Technique
- Import et export d'un fichier de club (.json).

### Correctifs
- Aucun. Un défaut mineur est connu : sur une ancienne sauvegarde qui contient déjà un doublon de nom ou de code, changer le nom ou le code est refusé sans message. Correction prévue en v0.34.

---

## v0.32 - Capitaine et seconde spécialité

### Gameplay
- Capitaine : désigne un capitaine parmi tes joueurs de champ. Il porte le brassard « C » et donne un léger bonus à sa ligne, environ +1 % d'effet. Sans choix de ta part, le jeu en propose un automatiquement, marqué « (auto) ».
- Seconde spécialité d'entraîneur : à partir du niveau 6, tu peux en choisir une deuxième pour 5 000 gils. Elle agit à moitié de la première.

### Interface
- Brassard « C » visible sur le capitaine, et mention « (auto) » quand le choix est automatique.
- Sélection de la seconde spécialité dans le profil de l'entraîneur.

### Contenu
- Actualité de l'écran titre mise à jour pour la v0.32.

---

## v0.31 - Un stade qui grandit

### Gameplay
- Le stade évolue par paliers (T1 à T4) : chaque palier se paie et ouvre des installations et des niveaux plus élevés selon ta division (Semi-Pro 3 : T1, Semi-Pro 2 : T2, Semi-Pro 1 : T3, division 3 et au-dessus : T4).
- Prix du palier (selon la division) : T2 de 7 000 à 9 000, T3 18 000, T4 40 000.
- Une relégation ne te fait rien perdre : installations et palier restent à toi.
- Le palier ne rapporte rien par lui-même : les revenus viennent toujours des installations.

### Interface
- Club › Finances : ligne Palier avec bouton « Agrandir », prix affiché et raison quand c'est impossible (division, fonds).
- Les tribunes autour de la Sphère grandissent avec le palier.
- Club › Personnalisation : 3 nouvelles eaux (Rubis, Olive, Ardoise), 3 nouveaux ballons (Lime, Rose, Argent), 4 styles de tribunes et la couleur des sièges.

### Contenu
- Règles du jeu : nouvelle section sur les paliers de stade.

---

## v0.30 - Identité du club

### Gameplay
- Tout est cosmétique : aucun effet sur les matchs ni sur l'économie.

### Interface
- Slogan du club (32 caractères), affiché sur la Fiche du club et à l'Accueil.
- Éditeur de blason 24×24 avec zoom ; les anciens blasons restent tels quels et passent en 24×24 sur demande.
- Palette portée à 60 couleurs.
- Nouveau sélecteur « Jeu porté » (Club › Personnalisation) : Auto, Domicile, Extérieur ou maillot Unique ; l'adversaire s'adapte à ton choix.
- Le jeton de la Sphère prend la forme de l'écusson, et le visiteur porte un anneau intérieur pour le distinguer.

### Contenu
- Maillots Domicile et Extérieur personnalisables.
- Quatre maillots Uniques à débloquer par code, dont deux avec un effet visuel (arrêté si les animations sont réduites ou désactivées).
- ULTIMATEST débloque aussi ces quatre maillots.

### Technique
- Les anciennes sauvegardes se chargent sans perte.

### Correctifs
- Un long slogan ne fait plus déborder la Fiche du club sur petit écran.

---

## v0.29 - Records, anti-titres et cérémonie de fin de saison

### Gameplay
- Nouveaux compteurs de carrière par joueur : distance de passes, passes longues, blocs.
- Titres de statistique supplémentaires et six anti-titres (les pires de la saison), plus un « Pire joueur » et le joueur de la semaine.
- Records du club et du jeu : un record battu est annoncé dans le Journal.
- Deux nouveaux titres de jeu (12 au total), débloqués par le jeu.

### Interface
- Cérémonie de fin de saison en 3 étapes, que tu peux passer à tout moment. Elle se désactive dans Options › Affichage.
- Palmarès : l'historique est replié par saison (les deux dernières sont dépliées).
- Fiche du joueur : carrière, records et distinctions.
- Club › Entraîneur : les Badges se replient sur petit écran (sous 700 px), plus de page trop longue sur mobile.
- Règles du jeu et actualité du titre mises à jour.

### Contenu
- Les Remerciements et les nouveautés du dernier patch restent affichés sur l'écran titre.

### Correctifs
- Le texte de la condition de Dynastie précise maintenant qu'il s'agit des championnats de division.
- Club › Entraîneur ne dépasse plus la hauteur prévue à 390 px.

---

## v0.28 - Titres de jeu, cadres de division et fonds animés

### Gameplay
- Dix Titres de jeu à gagner en jouant (championnats, coupes, défis, séries…), avec des paliers.
- Les Titres évidents sont visibles, grisés, avec leur condition et leur progression. Les secrets n'apparaissent qu'une fois obtenus.
- Sept cadres de portrait selon la division remportée.
- Compteurs de carrière conservés d'une saison à l'autre.
- Le mode « Auto » du titre et du cadre disparaît : rien n'est affiché tant que tu ne l'as pas choisi.

### Interface
- Club › Entraîneur : catalogue des Titres, titre au-dessus du nom (reflet lent au palier Diamant).
- Cinq fonds animés dans Options › Affichage › Fond.
- Nouvelle catégorie « Divers » dans le Journal. Les déblocages sont groupés dans une seule notification.
- Vocabulaire harmonisé : « Championnats gagnés ».

### Contenu
- Cinq codes de fond : THUNDERBG, FIREBG, AQUABG, LIGHTBG, DARKBG. ULTIMATEST débloque désormais tous les cosmétiques à code.

### Correctifs
- Les deux libellés « titres de champion » restants sont corrigés.

---

## v0.27 - Profil de l'entraîneur et codes

### Interface
- Le profil de l'entraîneur tient dans un seul bloc : portrait avec cadre, titre en petit au-dessus du nom, et un crayon pour modifier nom, portrait, cadre et titre.
- La liste des Distinctions est plus courte (« ×n »).
- Les sélecteurs de cadre et de titre restent masqués tant qu'aucun code n'a été entré.

### Contenu
- 12 codes dans Options › Codes : CREATOR, un cadre et un titre pour la foudre, le feu, l'eau, la lumière et les ténèbres, ainsi que ULTIMATEST qui débloque tout.
- Les cadres et titres sont animés (fixes si les animations sont réduites dans le système).

### Correctifs
- Le message d'erreur d'import de sauvegarde ne cite plus de numéro de version.
- Le vocabulaire est unifié : « Distinctions » pour ce qu'on gagne, « Titres » pour ce qu'on affiche.
- Deux libellés de ce vocabulaire restent à corriger dans la prochaine version.

---

## v0.26 - Distinctions et Palmarès

### Gameplay
- Récompenses de fin de saison pour toute la division : meilleur joueur, meilleur de chaque poste, meilleur espoir (23 ans ou moins), meilleurs buteur, passeur, passes, tacles, interceptions, récupérations, arrêts et clean sheets, et équipe type de la division. Il faut avoir joué au moins 60 % des matchs. Ces distinctions sont purement honorifiques.
- Le « Meilleur joueur » est évalué par rapport à son poste, pour ne pas toujours revenir à un attaquant.
- Nouvelles statistiques suivies pour tous les joueurs, par saison et en carrière : arrêts, clean sheets, tacles, interceptions et passes.
- Nouveaux titres : « Doublé des tournois » (les deux tournois la même saison, remplace « Double couronné ») et « Triplé » (champion de sa division et vainqueur des deux tournois la même saison).

### Équilibrage
- Défis ordinaires recalés en Semi-Pro : ils sont mieux équilibrés dans les trois divisions.

### Interface
- Nouvelle page Club › Palmarès : vitrine, récompenses de la saison, équipe type, lauréats du club et palmarès.
- Marqueurs de division à côté du blason : couronne à effet diamant (Élite), étoiles (D1 à D3) et triangles (Semi-Pro), en bronze, argent et or.
- Tu choisis ton titre affiché et ton cadre de portrait dans l'Entraîneur.
- Nouvelle page Options › Codes, avec les cadres de portrait animés Foudroyant et Enflammé.
- Règles du jeu complétées.

### Contenu
- Codes de test : CREATOR (titre « Le Créateur »), THUNDERFRAME (cadre foudroyant) et FIREFRAME (cadre enflammé).

### Technique
- Tests de navigation plus fiables ; scripts de test anciens archivés.

---

## v0.25 - Semi-Pro

### Gameplay
- Nouveau parcours Semi-Pro : tu pars du dernier niveau d'une pyramide à 7 divisions (104 clubs) et tu montes jusqu'à l'Élite.
- Licence professionnelle : pour accéder aux divisions pro, il faut une trésorerie d'au moins 20 000 gils, une confiance d'au moins 60 et une installation au niveau 1. Une fois obtenue, elle est acquise pour toute la partie.
- GAMOSIC est verrouillé en Semi-Pro.

### Équilibrage
- Recettes, staff, entretien et installations sont indexés sur la division ; budgets de départ de Semi-Pro ajustés (37 500 / 29 000 / 18 000 gils).
- Les Uniques du Marché suivent le niveau de la division en Semi-Pro.
- Plafonds de salaire et réputation de départ étendus aux 7 niveaux.

### Interface
- Nouvelle étape « Parcours » (Semi-Pro / Pro) à la création de la partie.
- Carte de la licence professionnelle avec ses trois conditions et messages d'avancement.
- L'actualité du titre et le message « sous réserve de la licence » sont corrigés.

### Technique
- Les anciennes sauvegardes (versions 11 et 12) ne sont plus acceptées : commence une nouvelle partie.
- Les tests de vérification complets sont désormais intégrés à la suite de tests.

### Correctifs
- Hauteur de l'Accueil à 390 px alignée sur la nouvelle cible.

---

## v0.24 - Légendes et GAMOSIC en 5 échelons

### Gameplay
- Le catalogue passe à 11 Uniques, dont Daymon Sky ; tous ont un potentiel de 93.
- Les Légendes (potentiel 98) existent dans GAMOSIC seulement : jamais dans un effectif, non vendables.
- La récompense de 800 gils n'est versée que si l'échelon joué est au moins celui de ta division ; en dessous, match libre.

### Équilibrage
- Plafond de salaire par division pour les Uniques (Élite 2 430, D1 900, D2 690, D3 530 par journée).
- Le Marché et l'équilibrage des Uniques sont remesurés (cliquet du potentiel, salaires).

### Interface
- GAMOSIC : menu d'échelon (Division 3 à Ultime), 11 Légendes consultables en lecture seule, plus haut échelon battu marqué ✓.
- Options : seul le groupe « Général » est ouvert à l'arrivée.

### Contenu
- GAMOSIC compte 11 joueurs ; OG Loska est remplaçant.

### Technique
- Les anciennes sauvegardes sont migrées automatiquement : les Uniques supprimés deviennent des joueurs ordinaires.

---

## v0.23 - Départ plus bas, thème Sombre seul

### Équilibrage
- Le monde démarre un peu plus bas : niveau de base 53 au lieu de 55 (D3 53, D2 57, D1 61, Élite 65).
- Potentiels tirés plus bas à la création des joueurs ; la valeur des joueurs et le niveau du Marché sont ajustés en conséquence.
- Public de départ ajusté au nouveau niveau.
- Défis : l'équipe prêtée suit mieux l'adversaire.
- Plafond de revenu par rang relevé à 3 600 pour le critère de sponsor.

### Interface
- Un seul thème : le Sombre. Le sélecteur de thème disparaît de l'écran titre et des Options.
- Options regroupées en menus déroulants : Général, Affichage, Son, Sauvegarde et journal, Partie.
- Affichage : interrupteurs « Fond animé » et « Effets glass » (remplacent l'ancien mode Simplifiée ; une ancienne sauvegarde reste compatible).

### Correctifs
- Le thème est posé avant le premier affichage, sans flash au chargement.

---

## v0.22 - Onglet Potentiel

### Interface
- Nouvel onglet « Potentiel » dans la fiche joueur : grade et valeur du potentiel, marge restante, plafond par caractéristique, profil de progression (âge où il ralentit, repères 30 et 35 ans), courbe de niveau par saison, caractéristiques clés du poste repérées par une étoile.
- Le thème est appliqué dès le chargement de la page (moins de flash) ; lettre X des badges de potentiel plus lisible.

---

## v0.21 - Profils de progression

### Gameplay
- Chaque joueur a un profil de progression (rapide, régulier, lent ou tardif) qui module son XP et fixe l'âge où il ralentit (26, 29, 32 ou 35 ans). Après cet âge, il ralentit au lieu de s'arrêter net. Le profil est fixé par le joueur : aucune sauvegarde à migrer.

### Interface
- Badges de potentiel avec liseré (fin de E à A, épais pour S, S+ et X) ; lettre X à deux couches.
- Thème sombre par défaut (le thème clair reste disponible).

---

## v0.20 - Échelle de potentiel E à X

### Gameplay
- Nouvelle échelle de potentiel de E à S (jusqu'à 95), avec S+ réservé aux futures Légendes et X à l'éditeur. Le maximum ordinaire passe à 95 de potentiel et 96 de caractéristique.
- L'auto-répartition des points d'entraînement suit les caractéristiques clés du poste ; la répartition manuelle reste possible au même total.

### Interface
- Badges de potentiel colorés par grade et légende dans les Règles du jeu.

---

## v0.19 - Mise à niveau

### Équilibrage
- Progression de l'XP recalibrée (vers 2,5 à 3 niveaux gagnés par saison).
- Les milieux n'ont plus qu'une seule ligne secondaire.
- Bonus des Guado réduits.
- Plus d'avantage du domicile en Défi.

### Interface
- Tutoriels en fenêtre, désactivables.
- Règles du jeu avec un exemple fixe.
- Historique des clubs traversés par chaque joueur.
- Traduction FR/EN complétée.

### Correctifs
- Nettoyage du moteur de match et de plusieurs écarts relevés au rééquilibrage.

---

## v0.18 - Rééquilibrage total

### Gameplay
- Les consignes en direct sont de nouveau actives et rééquilibrées.
- Le terrain rond utilise des distances en mètres pour les passes et les tirs.
- Avantage du domicile.
- Niveau de difficulté de l'IA.

### Équilibrage
- Gardiens et maîtrise des formations recalibrés.
- Tirs des Uniques attaquants ramenés à 70.

### Correctifs
- Fenêtre de mercato de mi-saison qui pouvait se rouvrir.
- Journal bilingue.
- Plusieurs ajustements d'interface.

---

## v0.17 - Recrutement, IA et enjeux

### Gameplay
- Le propriétaire fixe des objectifs ; un mauvais bilan mène au renvoi (après un sursis d'une saison) ; réputation du club.
- Les clubs de l'IA recrutent et s'entraînent avec des profils de style.
- Tu peux faire des offres aux autres clubs.
- Mercato de mi-saison de 9 joueurs, ouvert après le tournoi de mi-saison.

### Interface
- Écrans des objectifs, des offres et du bilan de fin de partie.

---

## v0.16 - Défis à thème

### Gameplay
- Récompenses de 300 à 1 200 gils selon le niveau, avec un plafond par saison.

### Contenu
- 16 défis (4 par niveau) à la place des 4 duels génériques : équipes 100 % d'une race (Humains, Hypellos, Ronso, Al Bhed, Guado), 100 % masculines, 100 % féminines, et GAMOSIC, l'équipe des Uniques ; équipes prêtées et contraintes spéciales.

---

## v0.15 - Divisions

### Gameplay
- Pyramide à quatre divisions (D3, D2, D1 à 16 clubs, puis l'Élite à 8) ; départ en D3 ; montées et descentes ; 30 journées en D1 à D3, 14 en Élite.
- Recettes, frais et prix des tournois suivent la division ; les salaires se reconvertissent quand on change de division.

### Contenu
- Un monde de 56 clubs.

---

## v0.14 - Défis et Tournois

### Gameplay
- Défi à la demande (12 défis en 4 niveaux, récompense plafonnée par saison).
- Tournois à 8 clubs en élimination directe, à la mi-saison et en fin de saison, avec inscription payante, invités et prix.

### Contenu
- Distinctions esthétiques (coupes or, argent et bronze, étoiles de blason, titres d'entraîneur, médailles de défi) au palmarès et sur le profil.

---

## v0.13 - Contrats et économie

### Gameplay
- Contrats de joueurs (durée, renouvellement, fin de contrat, salaires fixes) et joueurs libres.
- Prime de victoire variable ; sponsors avec objectifs ; mercato élargi hors saison (18 joueurs).

### Interface
- Page Contrats.
- Écran de fin de saison.
- Contrastes revus partout.
- Journal replié sur petit écran.

---

## v0.12 - Habillage

### Interface
- Le fond à bulles devient l'interface principale (l'ancienne devient « Simplifiée »).
- Police Square 721.
- Icônes SVG.

### Technique
- Fichier allégé de 114 Ko.

### Correctifs
- Un import de sauvegarde complète désormais le blason.

---

## v0.11 - Joueurs uniques et identité

### Interface
- Portraits en pixel art (24 × 32) et blason en pixel art avec éditeur 12 × 12.
- Tactique rapide.
- Cloche à gauche.
- Seuils de HP unifiés.

### Contenu
- 22 joueurs Uniques à noms et statistiques fixes, rares sur le Marché ; badge « Unique ».

---

## v0.10 - Ambiance

### Interface
- Mode d'affichage « Alt » (fond aquatique à bulles, verre flou, variantes jour et nuit).

### Contenu
- Cinq effets sonores synthétisés et une musique chiptune originale (désactivée par défaut).

---

## v0.9 - Lisibilité du match

### Interface
- Contour des jetons selon les HP (plein, tirets, pointillé).
- Une forme de jeton par club.
- Bilan de fin de match replié par défaut (jusqu'à 3 fois moins haut sur mobile).
- Noms complets sur le radar.

### Technique
- Fichier allégé de 53 Ko.

### Correctifs
- Contrastes.

---

## v0.8 - Règles du terrain

### Gameplay
- Huit joueurs par équipe (gardien + 7), effectif de départ de 12, banc de 4, 3 remplacements.
- Six formations (3-2-2, 2-3-2, 2-2-3, 3-3-1, 3-1-3, 1-3-3).
- Arrêt du match à 7 buts d'écart ; bonus pour l'attaquant seul.

### Interface
- Buts triangulaires sur le terrain rond.

---

## v0.7 - Modes

### Gameplay
- Sélecteur Saison / Entraînement ; match d'entraînement sans effet sur la saison.

### Interface
- Tableau de bord en deux colonnes sur grand écran.
- Comparatif d'équipe fusionné.
- Bilan de l'entraîneur.
- Cloche de notifications.

### Technique
- Journal de test exportable.

---

## v0.6.10 - Match et navigation

### Gameplay
- Trois plans d'équipe sauvegardables.
- Marché de 12 joueurs renouvelé toutes les 3 journées.
- Remplacements libres avant le coup d'envoi.

### Interface
- Match en trois colonnes, Sphère en plein écran.
- Six de départ modifiable depuis l'avant-match.

---

## v0.6.9 - Tactique et listes

### Gameplay
- Formations verrouillées par niveau ; jauge de maîtrise.
- Confirmation avant tout changement de spécialité d'entraîneur.

### Interface
- Tactique sur une seule page avec forces par zone.
- Filtres Poste, Race, Sexe, niveau et âge.
- Fiche joueur en feuille du bas sur mobile.
- Compte à rebours du Marché.

---

## v0.6.8 - Identité

### Interface
- Cadre de portrait sur la fiche joueur.

### Contenu
- Sexe des joueurs (textes accordés en FR et EN).
- 200 prénoms féminins, 200 masculins et 300 noms de famille.
- Hypellos plus rares et plus lents à progresser.

---

## v0.6.7 - Solidité

### Interface
- Entraînement en lignes.
- Tous les textes à 12 px ou plus.

### Technique
- Polices embarquées (plus aucun appel externe).

---

## v0.6.6 - Accueil actionnable

### Interface
- « À faire avant le match », fiche de l'adversaire, Journal complet avec filtres.

---

## v0.6.5 - Publication

### Technique
- Mise en ligne du jeu (GitHub Pages) et licence non commerciale.

---

## v0.6.4 - Consignes en direct

### Gameplay
- Consignes en pause par blocs de 6 phases (effets désactivés à ce stade).

---

## v0.6.3 - Première impression

### Interface
- Écran titre avec actualités, parcours de nouvelle partie (entraîneur, club, personnalisation), message de bienvenue, Fiche du club, Tableau de bord.

### Technique
- Sauvegarde par export, import et copier-coller.

---

## v0.6.2 - Navigation

### Interface
- Cinq sections et barre de navigation mobile.

---

## v0.6.1 - Sphère ronde

### Interface
- Terrain rond (la Sphère), receveur de la passe nommé dans le journal, bilan d'après-match retouché.

---

## v0.6 - L'expérience en match

### Gameplay
- Trois consignes de mi-temps ; infos de match (possession, fatigue).

### Interface
- Détail des duels, bilan d'XP, bandeaux de but.

---

## v0.5 - Rôles et composition

### Gameplay
- 9 postes de champ plus le gardien, spécialité de voie, adéquation unique, traits passifs.

---

## v0.4 - Fondations

### Gameplay
- Postes secondaires, formations débloquées par le niveau, stade, spécialités d'entraîneur, blason à trois couches.

### Interface
- Plus de défilement horizontal, carte joueur à 3 onglets, Règles du jeu.

### Technique
- Code découpé en modules pour tester.

---

## v0.3 - Races et profil

### Contenu
- 5 races ; côtés préférés ; entraînement individuel ; profil d'entraîneur ; page Club ; langue FR/EN et thèmes.

---

## v0.2 - Refonte

### Gameplay
- 8 caractéristiques inspirées de FFX avec HP, moteur par duels, XP et niveaux, finances détaillées.

---

## v0.1 - Première ébauche

### Gameplay
- Saison à 8 clubs, matchs en direct, marché et finances simples.
