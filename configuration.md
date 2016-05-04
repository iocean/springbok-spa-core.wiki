# Description
Module coeur de Springbok-spa, il comprend les fonctionnalités suivantes :
* Gestion des URLs de l'API REST
* Gestion des énumérations 
* Gestion de la recherche

# Dépendance JSPM
```bash
$ jspm install iocean:springbok/sprinbgok-spa-core
```

# Build
```bash
$ npm install
$ jspm install
```

# Tâches Gulp
```bash
$ gulp # lance les tests et la construction
$ gulp test # tests (ESLint & unitaires)
$ gulp process # construit le module (dist/sprinbok-spa-core.js)
$ gulp process-min # construit le module minifié (dist/springbok-spa-core.min.js)
$ gulp clean # nettoie le répertoire dist 
$ gulp lint # ESLint tous les fichiers JavaScript
$ gulp unit # lance les tests unitaires
```

# Guides
* [Configuration](configuration)
* [Ajouter des URLs de l'API REST](ajouter-urls-api-rest)
* [Construire le menu](menu)
* [Construire une recherche](recherche)
* [Manipuler des énumérations](manipuler-enumerations)