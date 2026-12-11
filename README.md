# Odyssey Live — aventures officielles

Ce dépôt accueillera les aventures officielles d'**Odyssey Live**. Il est encore vide : la première aventure arrive bientôt.

## Installer une aventure

Dans Odyssey Live, ouvrez le **Studio d'aventures** › **📦 Sources GitHub**. Ce dépôt y figure déjà comme source officielle. Choisissez **Voir le contenu**, cochez une aventure et ses langues (seules les voix de ces langues sont téléchargées), puis **Installer**. L'aventure arrive désactivée : activez-la dans **Aventures**.

Les mises à jour se font au même endroit (**Chercher les mises à jour**). Un aperçu montre ce qui change avant d'appliquer. Vos traductions, vos voix et les fichiers que vous avez modifiés ne sont jamais écrasés : en cas de conflit, la version du dépôt est rangée à côté.

## Organisation du dépôt

```
campagnes/<dossier>/campagne.json     l'aventure (format odyssey-campagne)
campagnes/<dossier>/langues/<code>.json   ses traductions
campagnes/<dossier>/voix/<code>/          ses voix, par langue
campagnes/<dossier>/decors/<type>/<id>/   ses décors propres
campagnes/<dossier>/...                   images et sons
```

Le dépôt ne contient que des données (json, png, jpg, webp, mp3, ogg, wav, md, txt), jamais de programme. Chaque version publiée porte une étiquette `vX.Y.Z`. Les formats sont décrits dans `formats/FORMATS.md` (§2 et §12) de l'outil Odyssey Live.

## Publier vos propres aventures

Vous pouvez créer votre propre dépôt GitHub, organisé de la même façon. Les joueurs l'ajoutent dans **Sources GitHub** : un avertissement leur rappelle qu'un dépôt non officiel n'est pas vérifié par l'équipe. Le skill `creer-aventure` de l'outil explique la méthode et les règles, notamment celles sur les droits.

---

*Official Odyssey Live adventures (coming soon). Install them from the Studio › GitHub Sources. Data only, versioned with `vX.Y.Z` tags.*
