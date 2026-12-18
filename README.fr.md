<h1 align="center">
  <img src="docs/figures/nexus-header.svg" width="100%" alt="Nexus Secure Core — Designed to resist. Engineered to survive." />
</h1>

<p align="center">
  <strong>Prototype de recherche · V0</strong> &nbsp; · &nbsp;
  <a href="README.md">English</a> &nbsp; · &nbsp;
  <a href="docs/WHITE_PAPER_FR.md">Livre blanc</a> &nbsp; · &nbsp;
  <a href="#mesures">Mesures</a>
</p>

**Nexus Secure Core** est un projet de recherche suisse. Son ambition est d’intégrer la sécurité dès la conception des applications. Chaque composant s’exécute dans une *cellule* avec ses propres droits. Si une cellule est compromise, l’objectif est de contenir l’incident pendant que les fonctions indépendantes continuent de travailler.

## 🎉 Un nouveau cap — 12 500 cellules Rust simultanées

**18 décembre 2026** · Essais internes sur Ubuntu ARM64 virtualisé

Nexus a franchi le cap des 12 500 cellules, soit plus de trois fois le palier précédent de 4 000 cellules. Sur deux passages comparables de dix secondes, **250 000 lectures sur 250 000 ont été confirmées dans les délais**, avec zéro lecture manquée, zéro créneau de contrôle sauté par la cellule indépendante et un nettoyage vérifié de toutes les instances de charge.

La VM dispose de 10 vCPU et de 6 908 Mio de RAM. Les deux passages utilisent huit workers et un quota CPU équivalent à neuf cœurs. Chaque cellule demande une lecture par seconde.

| Indicateur | Référence B4 | Confinement renforcé S1 |
| --- | ---: | ---: |
| Lectures confirmées dans les délais | 125 000 / 125 000 | 125 000 / 125 000 |
| Lectures par seconde | 12 500 | 12 500 |
| p99 du début du service à la confirmation | 1,012 ms | 1,197 ms |
| p99 du début du tour à la confirmation | 713,997 ms | 841,528 ms |
| Appel de révocation | 12,634 ms | 9,541 ms |
| Confirmation durable depuis la demande de révocation | 21,931 ms | 15,068 ms |
| Créneaux de 10 ms sautés par la cellule indépendante | 0 | 0 |
| Reprise de la cellule de remplacement A2 | 29,926 ms | 43,485 ms |
| CPU moyen pendant le traitement actif | 6,85 cœurs | 6,86 cœurs |
| Pic mémoire du groupe | 3 157,1 Mio | 3 166,6 Mio |
| PSS cumulée des cellules de charge | 1 474,4 Mio | 1 482,4 Mio |
| Instances nettoyées | 12 500 / 12 500 | 12 500 / 12 500 |

La version renforcée a réussi **103 contrôles ciblés de non-régression sur 103** (57 sous Windows et 46 sous Linux), ainsi que le passage en charge. La confirmation durable est 31,3 % plus rapide dans cette comparaison, tandis que la reprise de la cellule de remplacement et la latence en fin de distribution augmentent. Le pic mémoire du groupe progresse de 0,3 %. Toutes les lectures respectent encore l’échéance d’une seconde, sans bridage du quota CPU ni événement de manque de mémoire observé.

S1 renforce les composants de confinement Linux. Les tests individuels des nouvelles restrictions d’appels système, la reproductibilité des délais, la tenue dans la durée et la qualification de sécurité restent à approfondir. Ces mesures internes portent sur un prototype soumis à une charge synthétique fixe.

## 🎉 Le cap des 4 000 cellules simultanées est franchi

**17 et 18 décembre 2026** · Essais internes sur Ubuntu ARM64 virtualisé

Les 4 000 cellules ont chacune demandé une lecture par seconde. Sur les trois passages de dix secondes, **120 000 lectures sur 120 000 ont été confirmées dans les délais**. À la fin de chaque passage, le banc a vérifié le nettoyage des 4 000 instances une par une.

Le moment décisif arrive au **sixième tour**. Pendant que les lectures se poursuivent, le banc retire les droits d’une cellule témoin, vérifie son arrêt et démarre sa remplaçante. Une autre cellule poursuit son activité. Même au tour le plus long, la dernière des 4 000 confirmations est arrivée **88,3 ms avant l’échéance**.

![Temps de confirmation des 4 000 lectures de chaque tour. Les 30 tours se terminent en moins d’une seconde. Le plus long dure 911,7 ms au sixième tour du deuxième passage.](docs/figures/4000-fr.svg)

[Consulter les 30 temps par tour (CSV, en ms)](docs/results/4000-rounds.csv)

## Mesures

Le banc utilise des cellules Rust légères. La machine virtuelle dispose de 10 vCPU et de 6 908 Mio de RAM. Le groupe testé partage un quota CPU équivalent à deux cœurs. Les deux premiers passages utilisent la même version du code. Le troisième évalue une modification du lancement de la cellule de remplacement.

| Mesure | Passage 1 | Passage 2 | Passage 3 |
| --- | ---: | ---: | ---: |
| Lectures à temps | 40 000 / 40 000 | 40 000 / 40 000 | 40 000 / 40 000 |
| p99 du début du service à la confirmation | 0,946 ms | 1,043 ms | 1,078 ms |
| p99 du début du tour à la confirmation | 808,4 ms | 842,5 ms | 841,9 ms |
| Mémoire des 4 000 cellules avant les tours, somme des PSS | 477,7 Mio | 463,8 Mio | 453,7 Mio |
| Pic mémoire du groupe complet | 1 244,4 Mio | 1 228,6 Mio | 1 221,4 Mio |
| Démarrage des 4 000 cellules | 54,9 s | 52,9 s | 52,9 s |

Le p99 indique le délai dans lequel 99 % des lectures ont été confirmées. Le délai depuis le début du tour inclut l’attente avant la prise en charge. La PSS répartit les pages mémoire partagées entre les processus qui les utilisent. Le démarrage et le nettoyage se déroulent en dehors des dix secondes de mesure.

### La continuité pendant le retrait des droits

Dans les trois passages, les tentatives de réutiliser les anciens droits ont échoué comme prévu. La cellule indépendante a confirmé ses **64 lectures de contrôle** à chaque passage. Ces lectures sont comptées séparément des 120 000 lectures de charge. Au deuxième passage, la cellule a sauté un créneau de 10 ms.

<details>
<summary><strong>Délais de révocation, cadence et méthode de vérification</strong></summary>

| Contrôle au sixième tour | Passage 1 | Passage 2 | Passage 3 |
| --- | ---: | ---: | ---: |
| Retour de l’appel de révocation | 6,022 ms | 7,917 ms | 6,996 ms |
| Confirmation durable depuis la demande | 12,527 ms | 13,059 ms | 22,834 ms |
| Intervalle maximal entre confirmations de la cellule indépendante | 16,389 ms | 20,459 ms | 14,622 ms |
| Créneaux de 10 ms sautés | 0 | 1 | 0 |

Le troisième passage a respecté tous les créneaux, mais la vérification durable du retrait a pris plus de temps. Elle comprend une relecture indépendante après le retour de l’appel. Ces deux variations guident la suite du travail.

Lors du troisième passage, une erreur du lecteur de résultats a suspendu la production du bilan après la fin de l’essai. La relecture d’une copie de l’archive vérifiée a permis de récupérer les mesures avec les mêmes critères de contrôle.

</details>

### Ce qui a rendu ce cap possible

À charge identique sur **200 cellules**, la mémoire cumulée des clients légers est passée de **969,16 Mio en Python à 26,58 Mio en Rust** (−97,26 % en PSS). Le démarrage du lot est passé de 5,83 à 1,41 seconde. Cette comparaison porte sur les clients du banc. Le gain pour une application IA complète reste à mesurer.

Deux passages intermédiaires à **2 000 cellules** ont ensuite confirmé chacun 20 000 lectures dans les délais. À 4 000 cellules, les premières tentatives ont échoué dès le premier tour. Après optimisation du traitement des autorisations, le prototype a terminé les dix tours.

### Pourquoi ce résultat compte pour l’IA industrielle

Imaginons un assistant de maintenance qui consulte les dossiers des machines. Si son accès doit être retiré, une application indépendante de contrôle qualité doit pouvoir continuer à vérifier les pièces. C’est le comportement que Nexus cherche à rendre simple à intégrer dès le développement.

Le banc reproduit les opérations d’accès, de retrait et de reprise avec des clients légers. L’exécution de modèles IA et le pilotage d’une ligne de production restent à évaluer séparément.

## Essais précédents

<details>
<summary><strong>Quatre passages de cinq minutes et contrôles de reprise</strong> · 13 décembre 2026</summary>

**200 cellules · 240 000 lectures vérifiées dans les délais · 4 passages de 5 minutes**

Lors des essais internes du 13 décembre 2026 sous Ubuntu ARM64 virtualisé, les 60 000 lectures prévues à chaque passage ont abouti dans les délais. Le banc imposait 200 lectures par seconde. Le débit maximal reste à déterminer.

| Indicateur | Valeurs observées selon le passage |
| --- | ---: |
| Utilisation CPU moyenne | 39 à 40 % d’un cœur |
| Mémoire médiane | 1,12 à 1,13 Gio |
| p99 du début du service à la confirmation | 4,5 à 4,8 ms |
| p99 de l’échéance prévue à la confirmation | 411 à 428 ms |

La seconde mesure inclut l’attente avant le début du service. Elle explique pourquoi le délai perçu par le client peut dépasser largement le temps de traitement de sa demande.

#### Accès, continuité et reprise

La campagne interne de non-régression R2 a réussi ses **6 tests sur 6**.

| Scénario | Comportement observé |
| --- | --- |
| Accès hors périmètre | La cellule s’est vu refuser l’accès dans les cas testés. |
| Révocation | Les tentatives d’utiliser les droits retirés ont échoué. |
| Continuité | L’activité indépendante s’est poursuivie dans les scénarios ciblés. |
| Coupure de la machine virtuelle | Les deux scénarios ont réussi. La reprise a pris 171 à 233 ms après le démarrage de la VM. |
| Arrêt normal | Le contrôle final du nettoyage a réussi au quatrième passage. |

</details>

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

Les derniers essais à 12 500 cellules ont porté sur une charge imposée de 12 500 lectures par seconde pendant dix secondes. Le débit maximal, la tenue dans la durée et la reproductibilité sur d’autres machines restent à établir. Le prototype reste au stade de la recherche et ne bénéficie d’aucune certification de sécurité.

Le [livre blanc public](docs/WHITE_PAPER_FR.md) présente les principes de conception, les applications envisagées et les limites des résultats. Les détails d’implémentation restent confidentiels.

---

<p align="center">
  <strong>Maximum Resilience. Minimum Complexity.</strong><br />
  Développé en Suisse · Amador Perez
</p>
