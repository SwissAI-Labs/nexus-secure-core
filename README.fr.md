<p align="center"><img src="nexus-logo.svg" width="110" alt="Nexus Secure Core" /></p>

<h1 align="center">Nexus Secure Core</h1>

<p align="center"><strong>Designed to resist. Engineered to survive.</strong><br />Maximum Resilience. Minimum Complexity.</p>

<p align="center"><img src="https://img.shields.io/badge/Swiss-Made-red?style=for-the-badge" alt="Swiss Made" /> <img src="https://img.shields.io/badge/Status-V0%20prototype-087E8B?style=for-the-badge" alt="V0 prototype" /></p>

[English](README.md) · [Livre blanc](docs/WHITE_PAPER_FR.md)

## Vision

Nexus Secure Core est un projet suisse de recherche et développement sur la sécurité applicative. Son objectif est de contenir les incidents, préserver les fonctions indépendantes et permettre une reprise vérifiée, avec une complexité maîtrisée.

## Tableau de bord expérimental

**Qualification interne au 13 décembre 2026 · Ubuntu ARM64 virtualisé**

| Indicateur | Résultat observé |
| --- | ---: |
| Cellules testées | **200** |
| Lectures vérifiées cumulées (4 × 5 min) | **240 000** |
| Débit imposé et délivré | **200 lectures/s** |
| CPU moyen | **39–40 % d’un cœur** |
| Mémoire médiane | **1,12–1,13 Gio** |
| Non-régression R2 | **6 réussites / 6 tests** |

## Performances et régularité

![Régularité à 200 cellules](docs/figures/quota-fr.svg)

| Périmètre de mesure | p99 observé |
| --- | ---: |
| Début de service → confirmation | 4,5–4,8 ms |
| Échéance planifiée → confirmation | 411–428 ms |

Ces mesures ne sont pas interchangeables. Le débit testé n’est pas le débit maximal.

## Résilience et reprise

![Reprise après interruption de la VM](docs/figures/recovery-fr.svg)

Les durées observées (171–233 ms, arrondies) couvrent la séquence de reprise après démarrage de la VM, et non le redémarrage complet.

## Chronométrage à faible charge

![Activation du moteur](docs/figures/activation-fr.svg)

Sur huit observations en profil de développement : minimum 10,3 ms, médiane 12,6 ms, maximum 23,2 ms. Deux observations supplémentaires après redémarrage de l’hôte : 14,9 et 8,6 ms.

## Qualification fonctionnelle

| Domaine | Résultat interne observé |
| --- | --- |
| Isolation et contrôle d’accès | Refus des accès hors périmètre dans les cas testés |
| Révocation | Anciennes autorisations refusées |
| Continuité | Activité indépendante préservée dans les scénarios ciblés |
| Reprise | Restauration et vérification de l’état attendu |
| Interruptions | Deux scénarios de coupure VM qualifiés |
| Arrêt normal | Contrôle final de nettoyage réussi sur le quatrième passage |

## Campagnes de qualification — 7 au 11 décembre 2026

Le bilan interne du 11 décembre rapporte **122 tests de suite réussis** et **7 campagnes réussies sur 7**. Ces catégories sont distinctes et ne s’additionnent pas.

![Comparaison des profils de charge](docs/figures/campaign-comparison-fr.svg)

| Indicateur à 200 cellules configurées | Standard | Variable |
| --- | ---: | ---: |
| Communications autorisées | 60 057 | 55 654 |
| Débit observé (msg/s) | 200,00 | 185,19 |
| Latence IPC médiane (ms) | 1,709 | 1,714 |
| Latence client p99 (s) | 1,13 | 2,06 |

**115 711 communications autorisées** au total sur ces deux campagnes. Les mesures client incluent l’attente et ne sont pas comparables directement aux mesures IPC. Les résultats proviennent du bilan interne du 11 décembre, distinct des essais du 13 décembre présentés ci-dessus ; ils ne constituent pas un audit indépendant.

## Perspectives

Montée en charge progressive, endurance, analyse indépendante et qualification complémentaire des interruptions. Les résultats sont expérimentaux : ils ne constituent ni une certification ni une garantie de sécurité générale.

Le [livre blanc](docs/WHITE_PAPER_FR.md) présente la vision, les principes et les applications envisagées. Les mécanismes confidentiels ne sont pas décrits ici.

---

Développé en Suisse · Amador Perez
