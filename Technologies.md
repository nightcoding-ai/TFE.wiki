NODEJS
Python
 => NESTJS, , TYPEORM, POSTGRESQL, ANGULAR, BOOSTRAP, PRIMENG, 

# BACKEND

## Comparaison des technologies de développement

### NodeJS

![image](https://nodejs.org/static/images/logo-hexagon-card.png)

| Architecture | Vitesse | Extensibilité | Librairies | Cas d'utilisation | Communauté | Popularité | Facilité d'apprentissage |
|--------------|---------|---------------|------------|-------------------|------------|------------|--------------------------|
| Boucle d'événements à un seul thread pour gérer plusieurs clients en même temps. Dans l'ensemble moins de ressources dans l'ensemble, accélération de l'exécution des tâches. | Le code est exécuté en dehors du navigateur web. L'application est donc plus efficace en terme de ressources et fonctionne mieux. La nature non bloquante de Node.js et l'éxécution du moteur V8 la rend encore plus rapide. Choix préféré pour les applications en temps réel. | Coeur même de l'exécition, l'adaptation à plusieurs microservices est efficace et simple grâce à une communication légère et une exécution rapide pour chaque processus. Les applications peuvent être améliorées, scale horizontalement et verticalement. Ajout de nouveaux nodes au systèmes. Et verticalement on peut ajouter des ressources supplémentaires aux nodes déjà existants. NodeJS dispose également d'un cluster de modules intégré pour faciliter l'implémentationde la stratégie de clonage est l'une des meilleurs techniques pour les applications qui veulent gagner en extensibilité. | NodeJS possède des millions de paquets pour le développement. Ils sont gérés par NPM (Node packet manager). NPM est le plus grand écosystème de toutes les bibliothèques open-source au monde, avec plus d'un million de paquets, et qui continue à augmenter. NPM est gratuit à l'utilisation, des milliers de développeurs contribuent quotidiennement. NodeJS possède aussi un support de paquet très poussé. | Node.js est le mieux adapté aux applications en temps réel qui ont de nombreuses requêtes simultanées en raison de son architecture basée sur les événements. | Node.js est l’une des communautés de programmation les plus actives. Il y a toutes sortes de tutoriels, de vidéos et de modules qui ont été construits par la communauté pour la communauté. Ce qui fait que si un problème est rencontré, il y a de forte chances qu'il aie été déjà résolu par quelqu'un d'autre. | La popularité de Node.js a considérablement augmenté ces dernières années parce qu’il est incroyablement léger, très flexible, et a un vaste ensemble de bibliothèques qui rendent le développement plus facile. En outre, il est utilisé par des milliers d’entreprises, y compris les grands noms comme Twitter, Spotify, Reddit, Linkedin, et bien d’autres. | La documentation de NodeJS est très complète et traduite en plusieurs langues. |
--- 

### Python

![image](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c3/Python-logo-notext.svg/220px-Python-logo-notext.svg.png)

| Architecture | Vitesse | Extensibilité | Librairies | Cas d'utilisation | Communauté | Popularité | Facilité d'apprentissage |
|--------------|---------|---------------|------------|-------------------|------------|------------|--------------------------|
| Langage de programmation compilation en byte code ensuite en code machine via un interpréteur. Python ne supporte pas le multi-threading. Même si possibilité de créer les applications en utilisant des modules comme asyncio. | Python manque de vitesse par rapport à NodeJS. Python est un langage interprété, il ne convertit donc pas directement en langage machine. Son temps d'exécution plus long. Avec un single-flow, les demandes sont traitées beaucoup plus lentement. | N'est pas le meilleur en terme d'extensibilité, à cause de l'interpréteur. Du fait de ne pas supporter le multi-threading car il utilise GIL (global interpreter lock), qui ne permet pas à l'interpréteur python d'effectuer des tâches simultanément. | Les librairies et paquets sont gérés par pip (Pip installs Python). Pip est très rapide, fiable et facile à utiliser, il permet donc un développement efficace. | Python est optimisé pour l'applications de science des données, qui demande une analyse et une visualisation de celles-ci. On peut développer avec les frameworks comme Django ou Flask. | Python possède une grande communauté, du fait qu'il soit un langage assez ancien, il y a donc une communauté plus grande que celle de NodeJS. La communauté en ligne Python dispose de ressources fantastiques pour l’apprentissage et les conférences qui se déroulent partout dans le monde, populairement connu sous le nom de PyCon. | Python est le deuxième langage le plus aimé selon l’index de Tiobe, qui mesure la popularité des langages de programmation. Python est également l’un des meilleurs choix pour les projets de science des données et d’apprentissage automatique. | La documentation de Python est très complète et traduite en plusieurs langues. | 


```js

 CHOIX : NODEJS  // pour le développement de l'application web car plus adapté au développement web et pour son scaling.
 
```

---

## Frameworks NODEJS

### ExpressJS

![image](https://miro.medium.com/max/1400/1*i2fRBk3GsYLeUk_Rh7AzHw.png)

| Architecture | Vitesse | Extensibilité | Librairies | Cas d'utilisation | Communauté | Popularité | Facilité d'apprentissage |
|--------------|---------|---------------|------------|-------------------|------------|------------|--------------------------|
| Son architecture de codage  est rapide, simple et robuste s’harmonise bien avec la technologie Node.js. Il dispose d’une interface d’application plus fiable avec des demandes client-serveur mieux organisées et des interactions transparentes avec les utilisateurs. | Très rapide pour les requêtes client-serveur. | Express demande peu de ressource et peut donc être implémenté rapidemment via un fichier Docker| Aucune | Express est fait pour le développement d'application de façon rapide et minimaliste et ne compte que quelques lignes de code pour lancer le serveur de développement et la connexion à une possible base de données. | Il est le framework nodejs le plus populaire. Donc sa communauté est très grande. le nombre de tutoriels disponibles est vaste. | Comme cité avant il est le plus populaire et donc le plus utilisé des frameworks NodeJS. | L'apprendre est très facile car Express est simple d'utilisation et ne requière qu'une bonne connaissance du langage Javascript. |



---

### NestJS

![image](https://d33wubrfki0l68.cloudfront.net/e937e774cbbe23635999615ad5d7732decad182a/26072/logo-small.ede75a6b.svg)

| Architecture | Vitesse | Extensibilité | Librairies | Cas d'utilisation | Communauté | Popularité | Facilité d'apprentissage |
|--------------|---------|---------------|------------|-------------------|------------|------------|--------------------------|
| Son architecture de codage  est rapide, simple et robuste s’harmonise bien avec la technologie Node.js. Il dispose d’une interface d’application plus fiable avec des demandes client-serveur mieux organisées et des interactions transparentes avec les utilisateurs. | Très rapide pour les requêtes client-serveur. | NestJS demande peu de ressource et peut donc être implémenté rapidemment via un fichier Docker| Aucune | NestJS est fait pour le développement d'application de façon rapide et minimaliste et ne compte que quelques lignes de code pour lancer le serveur de développement et la connexion à une possible base de données. | Il est le framework qui se base sur Express . Donc sa communauté devient de plus en plus grande.  | Il évolue, commence à conquérir le coeur de plus en plus de développeur | L'apprendre est très facile car NestJS est simple d'utilisation et ne requière qu'une bonne connaissance du langage Typescript. |



---




# FRONTEND

## Comparaison des technologies de développement

### Angular.js

---

### React.js

---

### Vue.js

---