# Le Bistrot de Camille · fiches techniques

Site vitrine d'un restaurant (accueil, carte avec allergènes, contact et réservation). C'est le point de départ de mon application de **fiches techniques pour la cuisine**, que je construis pendant ma reconversion de cuisinier à développeur.

**Voir le site en ligne :** https://codeshadowing95.github.io/fiches-techniques/

![Capture de la page d'accueil](images/capture.png)

## Ce que fait le site

- **Accueil** : présentation du restaurant et plat du jour.
- **Carte** : entrées, plats et desserts, avec les allergènes de chaque plat (les 14 allergènes majeurs de la réglementation européenne).
- **Contact** : adresse, horaires d'ouverture et formulaire de réservation.
- Le site s'adapte au téléphone, à la tablette et à l'ordinateur.

## Technologies utilisées

- **HTML5** sémantique (`header`, `nav`, `main`, `article`, `footer`) et accessible (lien d'évitement, libellés de formulaire, tableau avec en-têtes).
- **CSS3** dans un seul fichier : variables, Flexbox pour le menu, Grid pour la carte, conception « mobile d'abord ».
- **Git** et **GitHub Pages** pour l'historique et la mise en ligne.

## Lancer le projet sur son ordinateur

Aucune installation n'est nécessaire : ouvre `index.html` dans ton navigateur, ou utilise l'extension Live Server de VS Code.

## Structure

```
fiches-techniques/
├── index.html              accueil
├── carte.html              la carte avec les allergènes
├── contact.html            horaires, adresse, réservation
├── css/style.css           la feuille de style unique
├── images/                 photo et capture d'écran
└── cahier-des-charges.md   ce que l'application devra faire
```

## Prochaines étapes

1. **Java** : la logique des fiches techniques (calcul du coût d'un plat, du coefficient, du prix conseillé).
2. **SQL / PostgreSQL** : enregistrer les fiches, les ingrédients et les allergènes dans une base de données.
3. **Spring Boot** : une API pour créer, lire, modifier et supprimer les fiches.
4. **Angular** : l'interface de l'application pour l'équipe de cuisine.
5. **Docker et intégration continue** : tester et mettre en ligne automatiquement.
6. **IA** : suggestion des allergènes d'une recette, toujours validée par le chef.
