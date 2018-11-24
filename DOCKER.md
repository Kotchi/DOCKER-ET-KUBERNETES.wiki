DOCKER

I-	PRESENTATION

Docker  est un outil conçu pour faciliter la création, le déploiement et l'exécution d'applications à l'aide de conteneurs. Les conteneurs permettent à un développeur de conditionner une application avec toutes les pièces dont il a besoin, telles que des bibliothèques et autres dépendances, et de l'expédier dans un package unique. Ainsi, grâce au conteneur, le développeur peut être assuré que l'application s'exécutera sur toute autre machine Linux, quels que soient les paramètres personnalisés de cette machine susceptibles de différer de la machine utilisée pour l'écriture et le test du code.

II-	AVANTAGES 

1- Déploiement rapide
Cela peut réduire le déploiement à quelques secondes. C’est parce qu’il peut créer un conteneur pour chaque processus et même ne pas démarrer un système d’exploitation. Ainsi, même sans se soucier du coût pour le rééquiper, ce serait plus élevé que ce qui est abordable, les données peuvent être créées aussi bien que détruites.

2-  Sécurité
Docker s'assure que les applications qui s'exécutent sur des conteneurs sont complètement séparées et isolées les unes des autres, du point de vue de la sécurité, en nous accordant un contrôle total sur la gestion et la gestion du trafic.

3- Simplicité et configurations plus rapides
La façon dont Docker simplifie les choses en est l’un des principaux avantages. Cela donne aux utilisateurs la possibilité de prendre leur propre configuration, de l'insérer dans le code et de la déployer sans problème. Toutefois, les exigences de l'infrastructure ne sont plus liées à l'environnement de l'application, car Docker peut être utilisé dans une grande variété d'environnements.

4- Efficacité CI
Avec l'aide d'un Docker, nous pouvons créer une image de conteneur et utiliser cette même image à chaque étape du processus de déploiement. Son avantage est la possibilité de séparer les étapes non dépendantes et de les exécuter en parallèle. De plus, le temps nécessaire pour passer de la fabrication à la production peut être considérablement réduit.
5- Intégration continue
S'agissant de l'intégration continue, Docker fonctionne bien dans le cadre de ses pipelines, avec des outils tels que Travis, Jenkins et Wercker. Ces outils peuvent enregistrer la nouvelle version en tant qu’image Docker. Chaque fois que notre code source est mis à jour, il vous suffit de lui attribuer un numéro de version, de le transférer vers Docker Hub, puis de le déployer en production.


III-	INCONVENIENTS 
1-	Les conteneurs ne fonctionnent pas à des vitesses nues
Les conteneurs consomment des ressources plus efficacement que les machines virtuelles. Toutefois, les conteneurs restent soumis à une surcharge de performances en raison de la superposition de réseaux, de l’interfaçage entre les conteneurs et le système hôte, etc. Si vous voulez une performance 100% métal nu, vous devez utiliser du métal nu, pas des conteneurs.

2-	L'écosystème des conteneurs est fracturé
 Bien que la plate-forme principale de Docker soit open source, certains produits de conteneur ne fonctionnent pas avec d'autres, généralement en raison de la concurrence entre les entreprises qui les soutiennent. Par exemple, OpenShift, la plate-forme de conteneur en tant que service de Red Hat, fonctionne uniquement avec l'orchestrateur Kubernetes.
3-	Le stockage de données persistant est compliqué 
De par leur conception, toutes les données contenues dans un conteneur disparaissent pour toujours lorsque le conteneur s'arrête, à moins que vous ne les sauvegardiez ailleurs auparavant. Il existe des moyens de sauvegarder des données de manière permanente dans Docker, tels que Docker Data Volumes, mais il s'agit sans doute d'un défi qui n'a toujours pas été résolu de manière transparente.
4-	Les applications graphiques ne fonctionnent pas bien
Docker a été conçu comme une solution permettant de déployer des applications serveur ne nécessitant pas d'interface graphique. Bien qu'il existe certaines stratégies créatives (telles que le transfert de vidéo X11) que vous pouvez utiliser pour exécuter une application graphique dans un conteneur, ces solutions sont au mieux encombrantes.
5-	Toutes les applications ne bénéficient pas des conteneurs 
En général, seules les applications conçues pour s'exécuter sous la forme d'un ensemble de microservices discrets peuvent tirer le meilleur parti des conteneurs. Sinon, le seul avantage réel de Docker est qu’il peut simplifier la livraison des applications en offrant un mécanisme d’emballage simple.
