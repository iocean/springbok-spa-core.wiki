# ```app.js``` de l'application utilisant le module :
```javascript
(function() {
    'use-strict';
    
    // Déclaration de la dépendance

    let app = angular.module('app', 'springbok.core');
    
    app.run(['endpoints', 'enums', 'pagination', function (endpoints, session, enums, pagination) {
        endpoints.setApiRootPath(CONFIG.api.endpoint); // configuration de l'URL de l'API REST
        session.setDefaultExpirationDurationInMilliseconds(1 * 3600 * 1000);
        enums.load(); // chargement des enums
        pagination.setDefaultAllMaxPerPage([25, 50, 100, 500, 1000]); // paginations proposées par défaut pour les search si non précisées 
    }]);
})();
```