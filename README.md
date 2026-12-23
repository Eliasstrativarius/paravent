# Paravent

Avant de donner un document à une IA, Paravent remplace les noms, les adresses, les téléphones, les mails et les numéros par des codes (`PERSONNE_1`, `ADRESSE_2`…). L'IA travaille sur la copie codée, puis Paravent remet les vrais noms dans sa réponse.

- Il lit les documents Word, Excel, PowerPoint, PDF et texte.
- Tout se passe dans ton navigateur, sur ton ordinateur. Rien n'est envoyé sur internet : tu peux couper le wifi pour vérifier.
- Il est gratuit et ne demande aucun compte.

## À savoir avant de t'en servir

**Relis toujours la copie codée, en entier, avant de la donner à une IA.** Paravent réduit beaucoup le risque, sans le supprimer. Il peut rater :

- un prénom ou un nom peu courant, surtout étranger, écrit sans « Mme » ni « M. » devant ;
- un nom de famille seul, un surnom, un nom en minuscules ;
- une rue sans numéro, une ville sans code postal, une plaque d'immatriculation ;
- dans Excel, un téléphone tapé comme un nombre, le nom des onglets, l'en-tête et le pied de page ;
- dans PowerPoint, le texte écrit dans le modèle des diapositives (le « masque ») ;
- le texte des images et des documents scannés.

Quand il a raté un nom dans le texte, tape-le dans la case « Il en manque ? » pour le cacher à son tour.

La table secrète permet de retrouver tous les noms : garde-la pour toi, ne la donne jamais à une IA.

## Télécharger Paravent

1. Sur un ordinateur, clique sur [Télécharger Paravent](https://github.com/Eliasstrativarius/paravent/archive/refs/heads/main.zip). Si le lien ne marche pas, clique en haut de cette page sur le bouton vert « Code », puis sur « Download ZIP ».
2. Ouvre le fichier téléchargé : double-clic sur Mac, clic droit puis « Extraire tout » sur Windows. Tu obtiens un dossier `paravent-main`.
3. Dans ce dossier, double-clique sur `Paravent.html`. Il s'ouvre dans ton navigateur, il n'y a rien à installer.

La suite est expliquée à l'écran, et en détail dans le [mode d'emploi](MODE_D_EMPLOI.md).

## Bibliothèques incluses

JSZip 3.10.2 (licence MIT), pdf.js 3.11.174 de Mozilla (licence Apache 2.0) et pdf-lib 1.17.1 (licence MIT). Leurs licences complètes sont dans [LICENCES_BIBLIOTHEQUES.md](LICENCES_BIBLIOTHEQUES.md).

## Licence

Paravent est sous [licence MIT](LICENSE) : tu peux l'utiliser, le copier et le modifier librement, sans garantie.

Créé par Céline, Mycélium.
