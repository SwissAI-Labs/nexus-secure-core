# Nexus Secure Core — livre blanc de synthèse

[English](WHITE_PAPER_EN.md) · [Présentation du projet](../README.fr.md)

Nexus Secure Core est un projet suisse de R&D sur la résilience des logiciels. Le prototype vise à limiter la propagation d’un incident, maintenir les fonctions indépendantes et reprendre à partir d’un état vérifié.

## Résultats observés au 13 décembre 2026

| Essai interne | Résultat observé |
| --- | --- |
| Charge à 200 cellules | Quatre passages de cinq minutes, avec 60 000 lectures vérifiées dans les délais par passage, soit 200 lectures/s. |
| Coupure de la VM en service | Reprise réussie des deux domaines. Les anciennes autorisations sont restées refusées et la publication a été rejouée sans doublon. |
| Coupure de la VM après révocation confirmée | La révocation a été retrouvée à l’identique après redémarrage. Le domaine indépendant a repris en premier et a poursuivi ses lectures après le retour du domaine affecté. |
| Chronométrage à faible charge | Quatre passages A/B en profil de développement. Activation médiane de 12,6 ms sur huit mesures, entre 10,3 et 23,2 ms. |
| Passage après redémarrage du PC | A et B ont réussi. Activation à 14,9 ms pour A et à 8,6 ms pour B. Les premières lectures ont pris 15,8 et 7,1 ms, attente de la requête comprise. |

Lors des deux coupures validées, la séquence de reprise jusqu’à disponibilité observée a pris environ 171 à 233 ms par domaine, après le démarrage de l’invité. Le chronométrage de l’activation relève d’un essai distinct.

## Périmètre et suite

Les résultats proviennent d’essais internes en VM Ubuntu ARM64. Le scénario d’écriture partielle pendant la coupure, les paliers supérieurs à 200 cellules, l’endurance et la reproduction indépendante restent à qualifier. Les débits observés correspondent à la charge d’essai.

Développé en Suisse · Amador Perez
