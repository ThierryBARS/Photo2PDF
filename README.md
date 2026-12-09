# Photo → PDF

Transforme des photos de feuilles en PDF, directement dans le navigateur du téléphone ou de l'ordinateur.

**Utiliser l'appli : https://thierrybars.github.io/Photo2PDF/**

Aucune installation, aucun compte. Tout le traitement se fait sur l'appareil : les images ne sont envoyées nulle part.

## Ce qu'elle fait

- **Prendre une photo** ou **choisir des images** existantes, plusieurs pages à la suite.
- **Détection automatique des bords** de la feuille et redressement de la perspective. Les coins et les bords restent ajustables à la main ; « Relancer la détection » recommence l'analyse.
- Par page : pivoter de 90°, miroir, cadrer sur la feuille ou garder l'image entière.
- **Filtres** : original, couleur améliorée, niveaux de gris, noir et blanc (texte). Un filtre peut s'appliquer à toutes les pages d'un coup.
- **Mise en page** : A4 avec image ajustée, ou taille réelle quand le format est connu ; format personnalisé possible (largeur × longueur en mm).
- **Qualité JPEG** : compacte, standard ou haute.
- **Nom de fichier** avec préfixe mémorisé, numéro et date/heure.
- **Compléter un PDF** existant avec de nouvelles pages.
- **Historique** : les 50 derniers PDF sont gardés dans ce navigateur, sur cet appareil uniquement, et peuvent être réenregistrés ou complétés.

## Technique

Un seul fichier `index.html`, sans serveur. La génération du PDF utilise [pdf-lib](https://pdf-lib.js.org/), chargée depuis cdnjs. Le fichier fonctionne aussi téléchargé et ouvert localement, tant que le navigateur a accès à internet pour charger pdf-lib et les polices.

## Crédits

- **Génération du PDF** : [pdf-lib](https://pdf-lib.js.org/), d'Andrew Dillon et ses contributeurs, sous licence MIT.
- **Polices** : [Archivo](https://fonts.google.com/specimen/Archivo) et [Inter](https://fonts.google.com/specimen/Inter), chargées depuis Google Fonts, sous licence SIL Open Font License.
- **Développement** : Thierry, avec l'aide de Claude (Anthropic).
