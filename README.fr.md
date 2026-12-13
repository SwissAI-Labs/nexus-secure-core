<p align="center"><img src="nexus-logo.svg" width="110" alt="Nexus Secure Core" /></p>

<h1 align="center">Nexus Secure Core</h1>

<p align="center"><strong>Designed to resist. Engineered to survive.</strong><br />Maximum Resilience. Minimum Complexity.</p>

<p align="center"><img src="https://img.shields.io/badge/Swiss-Made-red?style=for-the-badge" alt="Swiss Made" /> <img src="https://img.shields.io/badge/Status-V0%20prototype-087E8B?style=for-the-badge" alt="V0 prototype" /></p>

Nexus Secure Core est un projet suisse qui développe un socle de sécurité pour les applications. Son but est de limiter les conséquences d’une panne ou d’une intrusion à la partie touchée, afin que le reste de l’application puisse continuer à travailler.

Imagine une application industrielle dont une fonction d’import de documents devient suspecte. L’objectif est de pouvoir suspendre cette fonction et retirer ses accès pendant que les autres tâches continuent. La fonction isolée peut ensuite reprendre une fois son état vérifié.

**État du projet** — prototype de recherche et développement. Les résultats ci-dessous résument les essais réalisés sur une machine virtuelle Ubuntu ARM64 au 13 décembre 2026.

[English](README.md) · [Comportements validés](#comportements-validés) · [Résultats et graphiques](#résultats-et-graphiques) · [Livre blanc](docs/WHITE_PAPER_FR.md)

| 200 cellules D1 testées | 200 lectures vérifiées/s | 2 scénarios de coupure validés |
| :---: | :---: | :---: |

## Comportements validés

La campagne interne de non-régression du lot R2 couvre les cinq premiers scénarios avec six tests réussis, zéro échec et zéro ignoré. Les essais de disponibilité et de coupure sont des campagnes distinctes.

| Scénario | Comportement observé |
| --- | --- |
| 01 · Confinement et médiation | Les lectures autorisées aboutissent. Les accès hors périmètre sont refusés et l’activité indépendante se poursuit. |
| 02 · Révocation ciblée | Une ancienne autorisation est refusée sur un canal déjà ouvert après révocation. Le domaine indépendant continue de répondre. |
| 03 · Remplacement | Une nouvelle instance reprend le service avec une autorisation valide. L’ancienne instance est retirée et le domaine indépendant continue de fournir des lectures vérifiées. |
| 04 · Restauration d’état métier | Une reprise valide retrouve l’état métier attendu. Les copies obsolètes et les références incohérentes sont refusées dans les cas exercés. |
| 05 · Perte du superviseur | Les anciennes admissions restent refusées. Les deux domaines reprennent avec de nouvelles autorisations et le rejeu d’une publication confirmée laisse le résultat inchangé. |
| 06 · Écriture de publication interrompue | Le journal incomplet est refusé et conservé. La reprise sur l’état approuvé publie le résultat une seule fois et le rejeu laisse le résultat inchangé. |
| 07 · Interruption de la révocation | Lors d’un arrêt du processus de test, un état partiel maintient le domaine fermé. Après une révocation durable, l’ancien accès reste refusé et une nouvelle autorisation permet de reprendre. |
| 08 · Disponibilité du service | Le signal de disponibilité suit la première lecture vérifiée. Les états rejetés dans les cas exercés restent fermés. |
| 09 · Coupure de la VM en service | Les deux domaines redémarrent. Les anciennes admissions restent refusées et le rejeu ne crée aucun doublon. |
| 10 · Coupure après révocation confirmée | La révocation est retrouvée à l’identique avant la réconciliation. Le domaine indépendant reprend en premier et continue de lire après la reprise de l’autre. |
| 11 · Arrêts normaux | Les passages instrumentés A/B ont réussi. Sur le quatrième passage, le contrôle final a constaté la vidange des groupes de processus de cet essai. |

Les numéros servent au repérage dans ce tableau. Les lignes 01 à 05 correspondent à la série de non-régression. Les lignes 06 à 11 regroupent les essais complémentaires menés séparément.

## Résultats et graphiques

### Charge à 200 cellules

Sur quatre passages de cinq minutes, chacun a traité **60 000 lectures vérifiées dans les délais**, soit **200 lectures/s**. L’usage moyen a été de **39 à 40 % d’un cœur** et la mémoire médiane d’environ **1,12 à 1,13 Gio**. Le graphique montre le plus grand intervalle observé entre confirmations du domaine indépendant B, à débit offert constant. Le p99 entre début de service et accusé est de **4,5 à 4,8 ms**. Depuis l’échéance du tour, il est de **411 à 428 ms**.

![Régularité de B à 200 cellules](docs/figures/quota-fr.svg)

### Reprise après coupure

Les durées ci-dessous vont du début de la séquence de reprise à la disponibilité observée, après le démarrage d’Ubuntu. Elles incluent le démarrage du service et ses vérifications.

![Reprise du service après coupure](docs/figures/recovery-fr.svg)

### Chronométrage interne

Sur les quatre premiers passages à faible charge, `activate()` a pris **10,3 à 23,2 ms**, avec une médiane de **12,6 ms** sur huit observations en profil `dev`. Le cinquième passage, après redémarrage du PC, donne **14,9 ms pour A** et **8,6 ms pour B**.

![Activation du moteur](docs/figures/activation-fr.svg)

| Première requête côté serveur | Mesures observées |
| --- | --- |
| Quatre passages de référence | 65 µs à 3,868 ms, dont sept mesures sous 0,6 ms |
| Passage après redémarrage du PC | 15,77 ms pour A · 7,12 ms pour B |

Ce dernier chrono englobe l’attente de la requête et son traitement côté serveur. Le passage après redémarrage fournit un point de comparaison ponctuel.

## Périmètre et suite

Le débit maximal, les paliers supérieurs à 200 cellules, l’endurance et la reproduction indépendante restent à mesurer. La coupure pendant une écriture partielle reste à qualifier sur la VM. [Livre blanc de synthèse](docs/WHITE_PAPER_FR.md)

Développé en Suisse · Amador Perez
