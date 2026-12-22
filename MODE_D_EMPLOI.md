# Paravent : mode d'emploi

## À quoi ça sert

Avant de donner un document à une IA, tu remplaces les noms, les adresses, les téléphones, les mails et les numéros par des codes : `PERSONNE_1`, `ADRESSE_2`… L'IA travaille sur la copie sans savoir de qui on parle. Ensuite, l'outil remet les vrais noms dans sa réponse.

## L'installer

1. Ouvre le fichier `paravent-main.zip` que tu as téléchargé : double-clic sur Mac, clic droit puis « Extraire tout » sur Windows. Tu obtiens un dossier `paravent-main`.
2. Range ce dossier où tu veux, dans Documents par exemple.
3. Double-clique sur `Paravent.html` : il s'ouvre dans ton navigateur (Chrome, Safari, Edge ou Firefox). Rien à installer, pas de compte à créer.
4. Ajoute-le à tes favoris pour le retrouver vite.

## Anonymiser un document

1. Glisse tes documents dans le cadre, ou clique dedans pour les choisir. Tu peux en mettre plusieurs d'un coup.
2. Si tu sais déjà quels noms cacher (un client, ta structure), tape-les dans la case « Des noms à cacher à coup sûr ? ».
3. Clique sur « Chercher les informations sensibles ».
4. Vérifie la liste. Décoche ce qui n'a pas besoin d'être caché. Si un nom a été oublié, tape-le dans « Il en manque ? » et clique sur « Ajouter ».
5. Clique sur « Créer les copies anonymisées » et jette un œil à l'aperçu avant/après.
6. Télécharge les documents anonymisés, puis la table secrète.
7. Relis chaque copie en entier avant de la donner à une IA. S'il reste un nom, ajoute-le à l'étape « Vérifie » et refais la copie.

Tes originaux ne sont jamais touchés : l'outil fabrique des copies.

## La table secrète

C'est un petit fichier .csv (il s'ouvre dans Excel) qui dit qui se cache derrière chaque code. Range-le dans un dossier à toi. Ne le donne jamais à une IA et ne l'envoie à personne : avec lui, on retrouve tous les noms.

## Remettre les vrais noms

L'IA t'a rendu un compte rendu avec des `PERSONNE_1` partout ?

1. Va dans l'onglet « Remettre les vrais noms ».
2. Glisse la table secrète.
3. Colle la réponse de l'IA dans la case, ou glisse le document qu'elle t'a rendu.
4. Clique : les vrais noms reviennent. Le nom revient en entier : « Mme PERSONNE_1 » redevient « Mme Camille Exemple ».

## Garder les mêmes codes d'une fois sur l'autre

Dans « Réglages », partie « Reprendre une table déjà faite », glisse la table d'une fois précédente. Camille Exemple restera `PERSONNE_1` dans tous tes documents.

Dans les réglages, tu peux aussi :

- choisir des mots (« Personne A », « Adresse B ») à la place des codes ;
- cacher toutes les dates, pas seulement les dates de naissance ;
- noter les mots à ne jamais toucher.

## Ce que l'outil repère

- les noms de personnes : après Madame, M., Maître, Docteur…, après « Client », « Destinataire » ou « À l'attention de », un prénom suivi d'un nom, ou un NOM écrit en majuscules ;
- les entreprises et organismes (SARL, SAS, Cabinet, Association…) ;
- les adresses, les codes postaux et les villes ;
- les téléphones, les adresses mail, les comptes de réseaux sociaux (@…) et les adresses de sites web ;
- les dates et lieux de naissance ;
- les numéros de sécurité sociale, IBAN, cartes bancaires, numéros de dossier, de client, SIRET ;
- le nom de l'auteur caché dans les propriétés d'un fichier Word, PowerPoint ou Excel ;
- dans Word, les commentaires et le nom des personnes qui les ont laissés.

## Ce qu'il ne fait pas

- Il ne lit pas le texte des images (photo, scan, signature, logo). Un PDF scanné ne passe donc pas.
- Un PDF ressort en PDF, avec la même mise en page : chaque information cachée est recouverte d'un cadre blanc avec son code. Les pages y deviennent des images (avec un texte invisible déjà anonymisé, que l'IA peut lire) : le texte ne se sélectionne plus comme avant.
- Les codes-barres et QR codes (comme le « 2D-DOC » des factures) restent tels quels : ils peuvent contenir ton nom et ton adresse. Si besoin, recadre ou masque-les avant.
- Les anciens formats (.doc, .xls, .ppt) : ouvre-les et enregistre-les en .docx, .xlsx ou .pptx.
- Il peut rater un prénom ou un nom peu courant, surtout étranger, écrit sans « Mme » ni « M. » devant, un nom de famille seul, un surnom, un nom écrit en minuscules. Il peut aussi cacher un mot pour rien. C'est pour ça qu'il y a l'étape « Vérifie », et qu'il faut relire la copie.
- Il ne reconnaît ni une rue sans numéro, ni une ville sans code postal, ni une plaque d'immatriculation : ajoute-les à la main.
- Dans Excel, il traite le texte des cellules. Un téléphone tapé comme un nombre, le nom des onglets, l'en-tête et le pied de page restent visibles.
- Les commentaires récents d'Excel et de PowerPoint restent dans la copie, avec le nom et parfois le mail de leur auteur : supprime-les avant. Le modèle des diapositives (le « masque ») n'est pas traité non plus.

## Est-ce que c'est vraiment privé ?

Oui. La page fonctionne entièrement dans ton navigateur, sur ton ordinateur, et un verrou lui interdit toute connexion. Pour vérifier, coupe le wifi : tout marche pareil.

L'anonymisation réduit beaucoup le risque, sans le supprimer. Un document peut rester reconnaissable par son contexte (« la maire de la plus petite commune du canton »). Pour les documents très sensibles, santé ou juridique, demande-toi d'abord s'ils doivent vraiment passer par une IA.

## Mac ou Windows

Les deux. Sur Mac, si le double-clic ouvre autre chose qu'un navigateur : clic droit, « Ouvrir avec », puis Safari ou Chrome. Sur Windows : clic droit, « Ouvrir avec », puis Edge ou Chrome.
