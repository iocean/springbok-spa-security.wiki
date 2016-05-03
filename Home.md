# Description
Module securité de Springbok-spa, il comprend les fonctionnalités suivantes :
* Gestion de l'authentification
* Gestion des droits et profils

# Dépendance JSPM
```bash
$ jspm install iocean:springbok/sprinbgok-spa-security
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
$ gulp process # construit le module (dist/sprinbok-spa-security.js)
$ gulp process-min # construit le module minifié (dist/springbok-spa-security.min.js)
$ gulp clean # nettoie le répertoire dist 
$ gulp lint # ESLint tous les fichiers JavaScript
$ gulp unit # lance les tests unitaires
```

# Guides
* [Configuration](configuration)