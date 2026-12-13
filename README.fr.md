<p align="center"><img src="nexus-logo.svg" width="130" alt="Nexus Secure Core logo" /></p>

<h1 align="center">Nexus Secure Core</h1>

<p align="center"><strong>Designed to resist. Engineered to survive.</strong><br />Maximum Resilience. Minimum Complexity.</p>

<p align="center"><img src="https://img.shields.io/badge/Swiss-Made-red?style=for-the-badge" alt="Swiss Made" /> <img src="https://img.shields.io/badge/Status-V0%20prototype-087E8B?style=for-the-badge" alt="V0 prototype" /></p>

[English](README.md)

Nexus Secure Core est un projet suisse de recherche et de développement visant à concevoir un socle réutilisable pour des logiciels cyber-résilients. Son objectif est de limiter la propagation d'une compromission, de préserver les fonctions saines indépendantes et de restaurer un état de confiance vérifié.

**État du projet :** prototype V0 en cours de validation expérimentale sous Linux ARM64 virtualisé. Premiers résultats fonctionnels obtenus ; validation indépendante et industrielle à venir.

[Résultats expérimentaux](#résultats-expérimentaux) · [Architecture](#sécurité-native) · [Feuille de route](#feuille-de-route) · [Documentation](#documentation)

### Sécurité native

Nexus Cellular Architecture (NCA) explore une conception logicielle fondée sur des composants compartimentés, aux responsabilités et autorisations explicitement limitées. Nexus Secure Core constitue le socle de sécurité réutilisable ; Nexus IA est sa première application industrielle envisagée.

### Recherche et validation

Le projet vise à démontrer le confinement, la continuité opérationnelle et la reprise vérifiée par des tests reproductibles sur une infrastructure Linux dédiée. Des protections Linux natives équivalentes serviront de référence comparative. La sécurité, le fonctionnement et la stabilité précèdent l'optimisation.

## Résultats expérimentaux

- **200 cellules** — quatre passages de cinq minutes à 200 lectures vérifiées par seconde, avec 60 000 lectures dans les délais par passage.
- **Deux scénarios de reprise réussis** — coupure de la VM en service et après révocation confirmée.
- **Activation** — médiane de 12,6 ms sur huit observations à faible charge en profil de développement.

Les synthèses précisent le périmètre des essais, le passage après redémarrage et les validations à venir.

### Feuille de route

- V0–V2 : fondations et premières preuves expérimentales.
- V3 : vérification indépendante ciblée et consolidation.
- V4–V5 : extensions de recherche conditionnées à un besoin et à un bénéfice démontrés.

Ces étapes sont des objectifs, non des jalons déjà atteints. Aucune certification, protection universelle ou supériorité démontrée n'est revendiquée.


### Documentation

- [White Paper public — Français](docs/WHITE_PAPER_FR.md)
- [Public White Paper — English](docs/WHITE_PAPER_EN.md)

### Collaboration

Les critiques des spécialistes Linux, cybersécurité et ingénierie logicielle sont encouragées. Le projet vise à établir une base expérimentale crédible pour de futures collaborations, avec des limites explicites et des preuves reproductibles.

Développé en Suisse · Amador Perez

*L'intelligence artificielle n'est pas mon point de départ. Les problèmes du monde réel le sont.*

© 2026 Amador Perez.

