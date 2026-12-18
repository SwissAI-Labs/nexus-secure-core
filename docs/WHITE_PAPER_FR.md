# Nexus Secure Core — Livre blanc public

**Sécurité et résilience des applications · Prototype V0**  
SwissAI-Labs · Amador Perez · Suisse · 18 décembre 2026

[English](WHITE_PAPER_EN.md) · [Accueil](../README.fr.md) · [Mesures](#mesures) · [Historique](results/HISTORIQUE.md)

## Résumé

Lorsqu’un prestataire termine un diagnostic, l’exploitant veut pouvoir lui retirer l’accès aux relevés sans interrompre les contrôles en cours. Nexus Secure Core étudie cette question à l’échelle de chaque fonction logicielle. Une *cellule* est une instance qui exécute une fonction dans un périmètre de droits défini. La cellule peut perdre ses droits avant son arrêt. Son remplacement exige une nouvelle autorisation.

Les 17 et 18 décembre, les essais internes ont porté sur la continuité d’une fonction indépendante pendant cette transition. Le 18 décembre, deux passages à **12 500 cellules Rust légères** ont produit **250 000 confirmations à temps**. Chaque passage comportait une seule révocation. La cellule de contrôle indépendante a tenu tous ses créneaux dans les deux cas.

## Ce que l’exploitant doit pouvoir vérifier

Trois observations permettent de juger le comportement du système.

1. **Accès.** Après confirmation du retrait, une nouvelle demande fondée sur l’ancien droit doit être refusée. Une réponse autorisée auparavant peut arriver plus tard. Il faut donc connaître l’ordre des décisions. Le retrait laisse intactes les données déjà remises.
2. **Continuité.** La fonction indépendante doit produire de nouveaux résultats pendant la transition. On relève les créneaux sautés et l’intervalle maximal entre deux confirmations.
3. **Reprise.** L’exploitant doit pouvoir vérifier l’arrêt de l’ancienne instance, l’autorisation distincte de sa remplaçante et la première réponse de celle-ci. Le nettoyage est vérifié pour chaque instance.

## Cas d’usage proposé — Assistant de maintenance

Un atelier cherche à expliquer une hausse des rejets de sachets de 500 g. L’opératrice ouvre temporairement l’accès aux relevés de maintenance. L’assistant analyse un premier relevé. L’opératrice réduit ensuite l’accès aux seules données de la machine 42, dans la même conversation.

**Scénario prévu pour la démonstration**

```mermaid
flowchart LR
  A["Diagnostic en cours"] --> B["Retrait confirmé"]
  B --> C["Historique général<br/>Lecture refusée"]
  C --> D["Nouvelle autorisation<br/>Machine 42 uniquement"]
  D --> E["Nouveau relevé<br/>Lecture autorisée"]
  Q["Contrôle qualité"] --> R["Sachet 01<br/>500 g · Conforme"]
  R --> S["Sachet 02<br/>487 g · À isoler"]
  S --> T["Sachet 03<br/>501 g · Conforme"]
  style C fill:#fff1f1,stroke:#c62831,color:#17191b
  style S fill:#fff1f1,stroke:#c62831,color:#17191b
```

| Étape du démonstrateur | Résultat attendu à l’écran |
| --- | --- |
| Accès temporaire | L’assistant reçoit un relevé autorisé. L’opératrice voit le périmètre et la durée. |
| Retrait | L’opératrice reçoit la confirmation du retrait. La demande d’un relevé inédit dans l’historique général est refusée. |
| Nouvel accès | Après une nouvelle autorisation, l’assistant lit un relevé de la machine 42. L’accès général reste fermé. |
| Contrôle en parallèle | Le contrôle qualité détecte le sachet de 487 g, hors de la plage de 495 à 505 g. Il vérifie ensuite le sachet suivant. |

Le scénario prévoit une ligne simulée. L’opératrice conserve la décision métier. Les mesures publiées couvrent les cellules de test. L’expérience utilisateur avec une IA, le pilotage physique de machines et la sécurité fonctionnelle industrielle demandent des évaluations distinctes.

## Souveraineté et exploitation locale

Pour une PME, la question pratique est de savoir où vont ses données et qui peut les consulter. Le projet vise un déploiement sur l’infrastructure de l’entreprise. Un essai de souveraineté devra documenter l’emplacement du modèle, des sources, des journaux et des sauvegardes, identifier les flux sortants et vérifier le fonctionnement en cas de coupure du réseau externe.

Une interface commune devrait permettre à l’opérateur de voir les autorisations en vigueur, de les retirer et d’en vérifier les effets. Le temps nécessaire pour effectuer ces opérations et le risque d’erreur restent à mesurer avec des utilisateurs.

## Méthode de mesure

Le banc impose une lecture par cellule à chaque tour d’une seconde. Une lecture est à temps si sa confirmation arrive avant l’échéance du tour. Le décompte porte sur les 125 000 demandes attendues par passage, y compris celles qui resteraient sans réponse. Les contrôles indépendants sont comptés séparément.

- **Environnement.** Ubuntu ARM64 virtualisé, 10 vCPU, 6 908 Mio de RAM allouée. À 12 500 cellules, huit workers fixes partagent avec le reste du groupe un quota équivalent à neuf cœurs.
- **Durée.** Dix tours par passage. Le démarrage, le relevé de mémoire des cellules et le nettoyage ont lieu hors de la fenêtre de dix secondes. Le retrait se produit au sixième tour.
- **Latence.** Le 99ᵉ centile (p99) indique le délai dans lequel 99 % des lectures ont été confirmées. La mesure depuis le début du tour inclut l’attente avant service. La mesure depuis le début du service couvre uniquement la prise en charge jusqu’à la confirmation.
- **Mémoire.** La somme des PSS répartit le coût des pages partagées entre les processus utilisateurs. Le pic du groupe couvre un périmètre plus large et peut survenir à un autre moment.
- **Retrait.** Le retour de l’appel et la confirmation durable se mesurent à partir de la demande. La confirmation durable inclut une vérification indépendante. Le délai entre le début du tour et la demande renseigne sur le déroulement du scénario.

## Mesures

### 18 décembre 2026 · 12 500 cellules simultanées

B4 est la référence. S1 évalue le renforcement du confinement Linux. Chaque colonne décrit un passage distinct.

| Indicateur | B4 | S1 |
| --- | ---: | ---: |
| Lectures à temps | 125 000 / 125 000 | 125 000 / 125 000 |
| Cellules ayant obtenu dix confirmations à temps | 12 500 | 12 500 |
| p99 depuis le début du service | 1,012 ms | 1,197 ms |
| p99 depuis le début du tour | 713,997 ms | 841,528 ms |
| Dernière confirmation du tour le plus long | 773,599 ms | 937,370 ms |
| Démarrage des 12 500 cellules | 255,2 s | 256,1 s |
| Somme des PSS des cellules avant la charge | 1 474,4 Mio | 1 482,4 Mio |
| Pic mémoire du groupe | 3 157,1 Mio | 3 166,6 Mio |
| CPU moyen sur les intervalles actifs, en équivalents cœur | 6,85 | 6,86 |
| Instances nettoyées | 12 500 | 12 500 |

![Durée de chaque tour de B4 et S1. Les deux maxima surviennent au retrait des droits.](figures/12500-fr.svg)

[Temps de la dernière confirmation pour chacun des vingt tours, en millisecondes](results/12500-rounds.csv)

### Retrait et continuité au sixième tour

| Observation | B4 | S1 |
| --- | ---: | ---: |
| Demande de retrait depuis le début du tour | 86,397 ms | 133,305 ms |
| Retour de l’appel depuis la demande | 12,634 ms | 9,541 ms |
| Confirmation durable depuis la demande | 21,931 ms | 15,068 ms |
| Reprise de la remplaçante | 29,926 ms | 43,485 ms |
| Intervalle maximal entre confirmations indépendantes | 14,364 ms | 16,567 ms |
| Créneaux de contrôle de 10 ms sautés | 0 | 0 |

Sur S1, la demande est intervenue 46,908 ms plus tard dans le tour. La confirmation durable a pris 6,863 ms de moins après cette demande. Rapportée au début du tour, elle est donc arrivée vers **148,4 ms sur S1 et 108,3 ms sur B4**. Ces deux origines de temps répondent à des questions différentes.

La cellule indépendante a servi chaque créneau prévu. Les temps de réponse varient d’un créneau à l’autre, ce qui explique qu’un intervalle entre confirmations puisse dépasser 10 ms. Le groupe a terminé les deux passages sans bridage du quota CPU ni événement de mémoire épuisée. Les 103 contrôles ciblés de S1 ont réussi, dont 57 sous Windows et 46 sous Linux. Ils couvrent une sélection de comportements. Les nouvelles restrictions de confinement restent à éprouver individuellement.

### Mémoire des clients à 200 cellules

Dans une comparaison séparée à charge identique, la somme des PSS des clients légers est passée de 969,16 Mio en Python à 26,58 Mio en Rust, soit une baisse de 97,26 %. Le démarrage du lot est passé de 5,83 à 1,41 seconde. L’empreinte d’un modèle d’IA et de ses données de session reste à mesurer.

### 17 et 18 décembre 2026 · 4 000 cellules simultanées

Trois passages de dix secondes ont totalisé **120 000 lectures confirmées dans les délais**. Chaque seconde, les 4 000 cellules Rust légères devaient chacune recevoir une confirmation avant la fin du tour. Le tour le plus long a duré 911,7 ms. Le banc a vérifié la fermeture et le nettoyage de chaque instance après chaque passage.

Les trois passages se sont déroulés sur la même machine virtuelle Ubuntu ARM64, avec un quota CPU collectif équivalent à deux cœurs. Le lancement des cellules a pris de 52,9 à 54,9 secondes en dehors de la fenêtre de charge. Le pic de mémoire du groupe a varié de 1 221,4 à 1 244,4 Mio.

Au sixième tour, le banc a révoqué les droits d’une cellule témoin et vérifié son arrêt avant son remplacement. Les tentatives de réutiliser les anciens droits ont échoué. Une cellule indépendante a confirmé 64 lectures de contrôle à chaque passage. Le deuxième passage a sauté un créneau de 10 ms. Le troisième a évalué une modification du lancement de la remplaçante. Aucun créneau n’a été sauté sur ce passage, mais la confirmation durable de la révocation a pris 22,834 ms, contre 12,527 et 13,059 ms auparavant. Cette confirmation inclut une vérification indépendante après le retour de l’appel.

Le [bilan des trois passages](results/HISTORIQUE.md#mesures) précise les délais mesurés et les conditions de relecture du troisième passage. Le [tableau des 30 tours](results/4000-rounds.csv) donne, en millisecondes, le temps entre le début prévu de chaque tour et sa dernière confirmation.

### 13 décembre 2026 · 200 cellules sur cinq minutes

Quatre passages de cinq minutes à 200 cellules ont chacun délivré 60 000 lectures vérifiées dans les délais, soit 240 000 au total. La charge imposée était de 200 lectures par seconde, avec une utilisation CPU moyenne de 39 à 40 % d’un cœur et une mémoire médiane de 1,12 à 1,13 Gio sur Ubuntu ARM64 virtualisé.

La campagne interne R2 a réussi ses six tests. Des essais complémentaires ont porté sur la reprise, la continuité et les interruptions. Les durées observées de reprise après démarrage de la VM sont comprises entre 171 et 233 ms (arrondies).

## Limites et prochaines validations

Avec un passage par version, l’effet propre du durcissement sur la latence reste à établir. Les valeurs de révocation correspondent à deux événements observés. Une garantie de délai maximal ou une estimation du débit limite exigerait un protocole différent. Les durées, les quotas et les versions varient entre les paliers de 200, 4 000 et 12 500 cellules.

Les prochaines validations porteront sur la répétition des essais, plusieurs révocations sous charge prolongée, la continuité des accès indépendants et la reproduction sur une autre machine. Un essai d’intégration devra vérifier le retrait au cours d’une conversation IA avec des données synthétiques.

Le projet est un prototype de recherche. Les essais internes ne constituent ni un audit indépendant ni une certification. L’exploitant conserve ses dispositifs de sécurité industrielle, de sauvegarde et de supervision. Ce livre blanc publie les observations et la méthode d’évaluation. Le code du moteur, ses interfaces internes et les traces détaillées restent confidentiels.

[Retour à la présentation](../README.fr.md) · [Données et essais antérieurs](results/HISTORIQUE.md)
