Phases de tests de l'application 

Les phases de tests sont essentielles pour assurer la qualité et la fiabilité de l'application.

# Backend

## tests Unitaires

Les tests unitaires sont destinés à vérifier le bon fonctionnement des parties individuelles du backend, telles que les entités, les contrôleurs, les services, etc.

### PHP Unit

PHP Unit est un framework de test unitaire pour PHP qui permet de tester les classes et méthodes PHP. C'est un framework qui est fiable et qui bénéficie d'un bon support.

### Utilisation des tests

- J'ai utilisé les tests unitaires PHPUnit  pour valider le comportement des entités de l'application.
- Les entités sont une partie fondamentale de l'application, car elles représentent les données stockées dans la base de données utilisées par l'API.
- En testant les entités, on s'assure que les données sont correctement validées et que les relations entre les entités fonctionnent comme prévu.

# Frontend

## tests unitaires

### Vitest

Vitest est un framework de test unitaire JavaScript/TypeScript conçu spécifiquement pour tester des composants React. Il offre une approche simple et flexible pour écrire des tests unitaires pour les composants React. Vitest permet aux développeurs de tester l'interface utilisateur, le comportement et l'état des composants de manière isolée. Il prend en charge des fonctionnalités telles que le rendu de composants, la simulation d'événements, et l'assertion des résultats attendus. Vitest est apprécié pour sa simplicité et sa facilité d'intégration avec les projets React.

### Utilisation des tests

- Vitest est un excellent choix pour tester les composants React, car il offre une configuration flexible et permet de cibler des parties spécifiques des composants.

- Ces tests s'assurent que les composants React rendent correctement l'interface utilisateur, réagissent aux changements d'état et gèrent les interactions utilisateur.

## tests end to end

### Cypress

Cypress est un framework de test end-to-end open-source qui est principalement utilisé pour tester des applications web modernes. Il permet aux développeurs de simuler des interactions utilisateur réelles et de vérifier le comportement de l'application dans un navigateur. Cypress offre une expérience de test complète, y compris des fonctionnalités telles que la simulation de clics, de saisies utilisateur, et des vérifications en temps réel. Il est connu pour sa facilité d'utilisation, son exécution rapide des tests, et sa capacité à déboguer les tests directement dans le navigateur.

### Utilisation des tests

- Les tests end-to-end ont été effectués afin de garantir que l'ensemble de l'application fonctionne correctement.

-  Ils ont permit de simuler des scénarios utilisateur réels.

- J'ai testé des flux complets, tels que l'ajout de produits au panier, l'enregistrement et la connexion d'un utilisateur.

- Ces tests garantissent que l'application est prête pour une utilisation réelle et qu'elle répond aux attentes des utilisateurs finaux.
 
