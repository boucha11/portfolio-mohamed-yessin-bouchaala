# Portfolio personnel — mini-projet Web

Site vitrine étudiant multipage réalisé en HTML5, CSS et JavaScript. Le contenu est en français et les valeurs d’exemple sont à personnaliser avant la présentation.

## Ouvrir le site

Ouvrir `index.html` dans un navigateur. Le site ne nécessite ni installation ni serveur pour être consulté localement.

## Structure

```text
site-personnel/
├── index.html                 Accueil
├── css/style.css               Styles communs et responsive
├── js/main.js                  Menu mobile, quiz et formulaire mailto
├── assets/favicon.svg          Icône du site
├── pages/
│   ├── parcours.html
│   ├── competences.html
│   ├── projets.html             Matières, TP et projets
│   ├── experiences.html
│   ├── activites.html           Passions, qualités et événements
│   ├── quiz.html
│   ├── contact.html
│   └── temoignage.html          Témoignage sur l’IIT
├── rapport.md
└── presentation.md
```

## À personnaliser avant remise

1. Compléter les dates, détails du cursus, coordonnées et profils sociaux dans les pages.
2. Vérifier chaque compétence, matière, activité et expérience : supprimer les exemples qui ne correspondent pas à ta situation.
3. Réécrire le témoignage IIT avec ton avis réel.
4. Ajouter tes photos dans `assets/` si tu le souhaites et renseigner un texte `alt` descriptif.
5. Dans `pages/contact.html`, remplacer l’adresse e-mail et les liens de profils. Le formulaire compose un e-mail avec `mailto:` : l’envoi dépend de l’application de messagerie du visiteur.
6. Vérifier le quiz en répondant aux questions et préparer l’explication du JavaScript.
7. Capturer les pages pour le rapport après personnalisation.

## Déploiement GitHub Pages

1. Créer un dépôt GitHub personnel pour ce site.
2. Placer le contenu de ce dossier à la racine du dépôt et envoyer les fichiers (`git add`, `git commit`, `git push`).
3. Dans le dépôt, ouvrir **Settings → Pages**, choisir **Deploy from a branch**, puis sélectionner `main` et `/ (root)`.
4. Attendre la publication et ouvrir le lien indiqué par GitHub Pages. Tester la navigation, le quiz et l’affichage mobile depuis le lien public.
5. Reporter le lien dans le rapport et le fournir avec le dossier du site.

## Éléments de la grille d’évaluation couverts

- Accueil et navigation adaptative : page d’accueil et menu mobile.
- Diversité : tableaux, listes, cartes, liens, formulaires et contenu textuel.
- HTML sémantique : `header`, `nav`, `main`, `section`, `article`, `footer`, titres et formulaires labellisés.
- CSS : feuille commune, mise en page responsive et états interactifs.
- JavaScript + quiz : menu mobile, calcul de score sur 10 et correction des réponses.
- Rapport et lien d’hébergement : modèles fournis dans ce dossier, à compléter après déploiement.
