<p align="center"><img src="nexus-logo.svg" width="130" alt="Nexus Secure Core logo" /></p>

<h1 align="center">Nexus Secure Core</h1>

<p align="center"><strong>Designed to resist. Engineered to survive.</strong><br />Maximum Resilience. Minimum Complexity.</p>

<p align="center"><img src="https://img.shields.io/badge/Swiss-Made-red?style=for-the-badge" alt="Swiss Made" /> <img src="https://img.shields.io/badge/Status-V0%20prototype-087E8B?style=for-the-badge" alt="V0 prototype" /></p>

[English](README.md)

Nexus Secure Core est un projet suisse de recherche et de développement visant à concevoir un socle réutilisable pour des logiciels cyber-résilients. Son objectif est de limiter la propagation d'une compromission, de préserver les fonctions saines indépendantes et de restaurer un état de confiance vérifié.

**État du projet :** prototype V0 en cours de validation expérimentale sous Linux ARM64 virtualisé. Premiers résultats fonctionnels obtenus ; validation indépendante et industrielle à venir.

[Résultats expérimentaux](#résultats-expérimentaux--bilan-au-11-décembre-2026) · [Architecture](#sécurité-native) · [Feuille de route](#feuille-de-route) · [Documentation](#documentation)

### Sécurité native

Nexus Cellular Architecture (NCA) explore une conception logicielle fondée sur des composants compartimentés, aux responsabilités et autorisations explicitement limitées. Nexus Secure Core constitue le socle de sécurité réutilisable ; Nexus IA est sa première application industrielle envisagée.

### Quatre responsabilités fondamentales

| Fonction | Objectif |
|---|---|
| Trust | Autoriser les accès et l'exécution |
| Isolation | Imposer les limites et contenir la propagation |
| Integrity | Observer et vérifier la conformité |
| Recovery | Révoquer, confiner et régénérer depuis des références vérifiées |

L'architecture privilégie les restrictions natives Linux, les traitements locaux, une médiation de confiance minimale et des contrats d'exécution signés. Le client n'est pas considéré comme fiable. Le noyau et les autorités privilégiées restent des limites de confiance explicites.

### Recherche et validation

Le projet vise à démontrer le confinement, la continuité opérationnelle et la reprise vérifiée par des tests reproductibles sur une infrastructure Linux dédiée. Des protections Linux natives équivalentes serviront de référence comparative. La sécurité, le fonctionnement et la stabilité précèdent l'optimisation.

## Résultats expérimentaux — bilan au 11 décembre 2026

| Indicateur | Résultat rapporté |
|---|---:|
| Tests de la suite V0 réussis | 122 |
| Campagnes du banc V0.3 réussies | 7/7 |
| Échelle explorée | 200 cellules configurées |
| Communications autorisées (deux essais à 200 cellules) | 115 711 |
| Cycles de révocation et remplacement réussis (mêmes essais) | 37 |

### Essais à 200 cellules

| Indicateur | Standard | Charge variable |
|---|---:|---:|
| Durée | 5 min | 5 min |
| Communications autorisées | 60 057 | 55 654 |
| Débit observé | 200,00 msg/s | 185,19 msg/s |
| Latence IPC A médiane | 1,709 ms | 1,714 ms |
| Latence client p99, attente comprise | 1,13 s | 2,06 s |
| Révocations / remplacements | 19 | 18 |
| Refus après révocation / rejeu | 19 / 19 | 18 / 18 |
| Anomalies / tâches résiduelles signalées | 0 / 0 | 0 / 0 |

Les campagnes courtes ont également exploré les profils service décalé et CPU dégradé à 10 cellules. Les tests de la suite V0 et les campagnes du banc sont des catégories distinctes, non additionnables.

> **Périmètre des résultats :** essais internes sur une VM Ubuntu ARM64, avec charge de l'hôte non maîtrisée. Les latences IPC et client mesurent des périmètres différents. Ces résultats ne constituent ni un audit indépendant, ni une certification, ni une preuve de capacité maximale. Les essais prolongés, la montée en charge et la validation indépendante restent à approfondir.

### Référence initiale — 10 décembre 2026

| Indicateur | Résultat préliminaire |
|---|---:|
| Tests et témoins réussis | 119 (92 Rust/Cargo, 25 Python, 2 témoins noyau) |
| Révocation complète, médiane | 7,384 ms |
| Arrêt du cgroup, médiane | 2,421 ms |

Les essais ont notamment couvert Landlock, seccomp, cgroup v2, l'arrêt des descendants, le refus d'anciennes autorisations et la continuité d'une cellule indépendante. Une faiblesse de mémoire partagée System V a été identifiée et corrigée, puis soumise à des tests de non-régression.

#### Capacités vérifiées dans les scénarios testés

| Domaine | Résultat observé |
|---|---|
| Exécution native Linux ARM64 | Compilation Rust hors ligne et exécution des cellules Python réussies |
| Médiation et autorisations | Refus des autorisations expirées ou révoquées, des empreintes incorrectes et des résultats non conformes |
| Isolation Landlock et seccomp | Opérations interdites bloquées ; restrictions héritées par les processus enfants |
| Démarrage sécurisé | Profil signé incorrect ou confirmation des protections absente : exécution refusée |
| Révocation cgroup v2 | Arrêt de la cellule et de ses descendants, y compris lorsque le processus principal a déjà disparu |
| Continuité opérationnelle | Une cellule indépendante reste active pendant la révocation de la cellule ciblée |
| Reprise contrôlée | Redémarrage depuis un état approuvé dans les scénarios testés |
| Mémoire partagée | Accès System V résiduel identifié puis bloqué dans le profil testé ; nouvelle cellule incapable de rattacher l'ancien segment |

Les essais de mémoire partagée POSIX, memfd et mmap apportent également des éléments préliminaires ; ils ne démontrent pas une couverture exhaustive de tous les canaux de communication ou de persistance.

#### Évolution des mesures

| Mesure médiane | Avant correction | Après correction |
|---|---:|---:|
| Révocation complète | 12,330 ms | 7,384 ms |
| Arrêt du cgroup | 2,379 ms | 2,421 ms |

Huit paires de mesures dans la même VM. Aucune dégradation notable observée sur cet échantillon ; la baisse de latence globale ne peut pas être attribuée à la correction seule. Les résultats sont rapportés par le projet et restent à reproduire indépendamment.

Mesures préliminaires rapportées par le projet, sur une VM Ubuntu ARM64 et un petit échantillon (huit mesures après correction). Elles ne constituent ni un audit indépendant, ni une certification, ni un benchmark industriel. Les premiers essais IPC et sous charge sont présentés ci-dessus ; leur qualification approfondie reste à réaliser.

À plus long terme, la recherche explorera une chambre de régénération sécurisée, une réserve de modèles de cellules vérifiés et un confinement préventif sélectif. Ces concepts ne sont pas implémentés ni validés et ne modifient pas le périmètre V0.

### Feuille de route

- V0–V2 : fondations et premières preuves expérimentales.
- V3 : vérification indépendante ciblée et consolidation.
- V4–V5 : extensions de recherche conditionnées à un besoin et à un bénéfice démontrés.

Ces étapes sont des objectifs, non des jalons déjà atteints. Aucune certification, protection universelle ou supériorité démontrée n'est revendiquée.


### Documentation

- [White Paper public — Français](docs/Nexus_Secure_Core_V032_Public_FR_RevA.pdf)
- [Public White Paper — English](docs/Nexus_Secure_Core_V032_Public_EN_RevA.pdf)

### Collaboration

Les critiques des spécialistes Linux, cybersécurité et ingénierie logicielle sont encouragées. Le projet vise à établir une base expérimentale crédible pour de futures collaborations, avec des limites explicites et des preuves reproductibles.

Développé en Suisse · Amador Perez

*L'intelligence artificielle n'est pas mon point de départ. Les problèmes du monde réel le sont.*

© 2026 Amador Perez.

