<h1 align="center">
  <img src="docs/figures/nexus-header.svg" width="100%" alt="Nexus Secure Core — Designed to resist. Engineered to survive." />
</h1>

<p align="center">
  <strong>Prototype de recherche · V0</strong> &nbsp; · &nbsp;
  <a href="README.md">English</a> &nbsp; · &nbsp;
  <a href="docs/WHITE_PAPER_FR.md">Livre blanc</a> &nbsp; · &nbsp;
  <a href="#mesures">Mesures</a>
</p>

**Nexus Secure Core** est un projet de recherche suisse qui intègre le contrôle des accès et la reprise dès la conception des applications. Chaque composant fonctionne dans une *cellule* avec ses propres autorisations. L’objectif est de contenir un incident dans une cellule pendant que les cellules indépendantes poursuivent leur activité.

### Un exemple dans l’IA industrielle

Un assistant IA de maintenance accède temporairement aux dossiers des machines. Un responsable doit pouvoir lui retirer cet accès pendant qu’une application indépendante de contrôle qualité continue de vérifier les pièces.

Ce scénario illustre un usage envisagé. Les essais internes présentés ici portent sur les décisions d’accès, la continuité et la reprise en environnement contrôlé.

## Mesures

**200 cellules · 240 000 lectures vérifiées dans les délais · 4 passages de 5 minutes**

Lors des essais internes du 13 décembre 2026 sous Ubuntu ARM64 virtualisé, les 60 000 lectures prévues à chaque passage ont abouti dans les délais. Le banc imposait 200 lectures par seconde. Le débit maximal reste à déterminer.

| Indicateur | Valeurs observées selon le passage |
| --- | ---: |
| Utilisation CPU moyenne | 39 à 40 % d’un cœur |
| Mémoire médiane | 1,12 à 1,13 Gio |
| p99 du début du service à la confirmation | 4,5 à 4,8 ms |
| p99 de l’échéance prévue à la confirmation | 411 à 428 ms |

La seconde mesure inclut l’attente avant le début du service. Elle explique pourquoi le délai perçu par le client peut dépasser largement le temps de traitement de sa demande.

### Accès, continuité et reprise

La campagne interne de non-régression R2 a réussi ses **6 tests sur 6**.

| Scénario | Comportement observé |
| --- | --- |
| Accès hors périmètre | La cellule s’est vu refuser l’accès dans les cas testés. |
| Révocation | Les tentatives d’utiliser les droits retirés ont échoué. |
| Continuité | L’activité indépendante s’est poursuivie dans les scénarios ciblés. |
| Coupure de la machine virtuelle | Les deux scénarios ont réussi. La reprise a pris 171 à 233 ms après le démarrage de la VM. |
| Arrêt normal | Le contrôle final du nettoyage a réussi au quatrième passage. |

<details>
<summary><strong>Continuité selon le quota CPU</strong> · 200 cellules</summary>

Le graphique indique le plus long intervalle entre deux confirmations du composant indépendant B. Le banc a imposé la même charge à chaque passage.

![Intervalles maximaux entre confirmations selon le quota CPU, de 18,0 à 44,0 ms](docs/figures/quota-fr.svg)

</details>

<details>
<summary><strong>Reprise après une coupure</strong> · 2 scénarios</summary>

Les durées couvrent la reprise du service une fois le système invité démarré. Les essais ont aussi vérifié que le système avait retrouvé l’état attendu.

![Quatre mesures de reprise du service après le démarrage de la VM, de 171 à 233 ms](docs/figures/recovery-fr.svg)

</details>

<details>
<summary><strong>Activation du moteur à faible charge</strong> · Profil de développement</summary>

Sur huit observations, l’activation a pris de 10,3 à 23,2 ms, avec une médiane de 12,6 ms. Deux mesures supplémentaires après redémarrage de l’hôte ont donné 14,9 et 8,6 ms.

![Dix durées d’activation du moteur, dont deux après redémarrage de l’hôte](docs/figures/activation-fr.svg)

</details>

<details>
<summary><strong>Campagnes antérieures</strong> · 7 au 11 décembre 2026</summary>

Le bilan interne du 11 décembre rapporte **122 tests réussis** et **7 campagnes réussies sur 7**. Ces deux décomptes sont distincts. Les deux profils de charge ci-dessous totalisent **115 711 communications autorisées** dans cette série antérieure.

| Indicateur à 200 cellules configurées | Standard | Variable |
| --- | ---: | ---: |
| Communications autorisées | 60 057 | 55 654 |
| Débit observé (messages/s) | 200,00 | 185,19 |
| Latence IPC médiane (ms) | 1,709 | 1,714 |
| Latence client p99 (s) | 1,13 | 2,06 |

La latence côté client inclut l’attente. Les mesures IPC et client couvrent des intervalles différents et utilisent des centiles différents. Cette série est distincte des essais du 13 décembre.

![Communications et débits observés sous charge standard et variable](docs/figures/campaign-comparison-fr.svg)

</details>

## Portée et perspectives

Ces résultats proviennent d’essais internes. Les prochaines étapes portent sur l’évaluation indépendante, l’endurance, la montée en charge et d’autres scénarios d’interruption. Le prototype ne bénéficie d’aucune certification ni garantie générale de sécurité.

Le [livre blanc public](docs/WHITE_PAPER_FR.md) présente les principes de conception, les applications envisagées et les limites des résultats. Les détails d’implémentation restent confidentiels.

---

<p align="center">
  <strong>Maximum Resilience. Minimum Complexity.</strong><br />
  Développé en Suisse · Amador Perez
</p>
