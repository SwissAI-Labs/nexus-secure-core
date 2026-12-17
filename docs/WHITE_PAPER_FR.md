# Nexus Secure Core — Livre blanc public

**Designed to resist. Engineered to survive.**  
*Maximum Resilience. Minimum Complexity.*

Recherche et développement suisse · Décembre 2026 · Amador Perez

[English](WHITE_PAPER_EN.md) · [Résultats expérimentaux](../README.fr.md)

## 1. Résumé exécutif

Nexus Secure Core explore une approche de la sécurité applicative centrée sur le confinement des incidents et la continuité des fonctions indépendantes. Le projet vise un socle réutilisable, sobre en ressources et suffisamment simple pour être maintenu et évalué. Il s'agit d'un prototype de recherche, non d'un produit certifié.

## 2. Vision et motivation

La transformation numérique multiplie les interdépendances entre logiciels, données et équipements. Une défaillance locale peut alors perturber des activités qui n'ont aucun rapport direct avec son origine. La prévention reste indispensable, mais elle doit être complétée par la capacité à limiter les conséquences d'un incident et à rétablir un fonctionnement fiable.

Nexus Secure Core ambitionne de faire de cette résilience une propriété de conception, plutôt qu'une correction ajoutée après le développement.

## 3. Principes de conception

- **Confinement :** limiter le périmètre affecté par un incident.
- **Continuité :** préserver les activités indépendantes lorsque les conditions de sécurité le permettent.
- **Reprise vérifiée :** privilégier un état cohérent plutôt qu'un redémarrage aveugle.
- **Sobriété :** maîtriser les ressources et la complexité opérationnelle.
- **Évaluabilité :** établir les résultats à partir de mesures et de critères observables.

Ces principes décrivent des objectifs fonctionnels. Les mécanismes internes, interfaces et détails d'implémentation confidentiels sont volontairement exclus de cette publication.

## 4. Applications envisagées

| Domaine | Exemple d'intérêt potentiel |
| --- | --- |
| Industrie et production | Préserver des fonctions de suivi de production indépendantes d'un module documentaire défaillant. |
| Intelligence artificielle | Encadrer les activités de composants IA et limiter les conséquences d'une erreur locale. |
| Robotique et automatisation | Contribuer à la résilience des services logiciels auxiliaires, sans remplacer les dispositifs de sécurité fonctionnelle. |
| Applications d'entreprise | Réduire les interruptions généralisées et faciliter une reprise ciblée. |
| Cybersécurité | Compléter les dispositifs de prévention, détection et réponse existants. |

Ces exemples sont des pistes d'intégration, pas des déploiements validés. Chaque usage exige une analyse des risques et une qualification spécifique.

## 5. Méthodologie expérimentale

La qualification distingue les refus attendus, la continuité des activités indépendantes, la cohérence après reprise et les performances. Les essais de charge mesurent un débit utile à effectif et durée définis ; les essais de chronométrage à faible charge répondent à une question différente. Les résultats de reprise excluent le démarrage du système invité.

## 6. Résultats expérimentaux

### 17 et 18 décembre 2026 · 4 000 cellules simultanées

Trois passages de dix secondes ont totalisé **120 000 lectures confirmées dans les délais**. Chaque seconde, les 4 000 cellules Rust légères devaient chacune recevoir une confirmation avant la fin du tour. Le tour le plus long a duré 911,7 ms. Le banc a vérifié la fermeture et le nettoyage de chaque instance après chaque passage.

Les trois passages se sont déroulés sur la même machine virtuelle Ubuntu ARM64, avec un quota CPU collectif équivalent à deux cœurs. Le lancement des cellules a pris de 52,9 à 54,9 secondes en dehors de la fenêtre de charge. Le pic de mémoire du groupe a varié de 1 221,4 à 1 244,4 Mio.

Au sixième tour, le banc a révoqué les droits d’une cellule témoin et vérifié son arrêt avant son remplacement. Les tentatives de réutiliser les anciens droits ont échoué. Une cellule indépendante a confirmé 64 lectures de contrôle à chaque passage. Le deuxième passage a sauté un créneau de 10 ms. Le troisième a évalué une modification du lancement de la remplaçante. Aucun créneau n’a été sauté sur ce passage, mais la confirmation durable de la révocation a pris 22,834 ms, contre 12,527 et 13,059 ms auparavant. Cette confirmation inclut une vérification indépendante après le retour de l’appel.

Le [bilan des trois passages](../README.fr.md#mesures) précise les délais mesurés et les conditions de relecture du troisième passage. Le [tableau des 30 tours](results/4000-rounds.csv) donne, en millisecondes, le temps entre le début prévu de chaque tour et sa dernière confirmation.

### 13 décembre 2026 · 200 cellules sur cinq minutes

Quatre passages de cinq minutes à 200 cellules ont chacun délivré 60 000 lectures vérifiées dans les délais, soit 240 000 au total. La charge imposée était de 200 lectures par seconde, avec une utilisation CPU moyenne de 39 à 40 % d’un cœur et une mémoire médiane de 1,12 à 1,13 Gio sur Ubuntu ARM64 virtualisé.

La campagne interne R2 a réussi ses six tests. Des essais complémentaires ont porté sur la reprise, la continuité et les interruptions. Les durées observées de reprise après démarrage de la VM sont comprises entre 171 et 233 ms (arrondies).

## 7. Limites et feuille de route

Les essais à 200 et 4 000 cellules diffèrent par leur durée, leur charge et les versions évaluées. Ils ne permettent pas de calculer un facteur d’accélération. Le nombre de cellules légères ne prédit pas le nombre de modèles IA qu’une machine pourrait exécuter.

Les priorités sont la régularité du retrait des droits, la continuité des fonctions indépendantes, l’endurance sous charge et la reproduction indépendante. Le débit maximal et les limites sur d’autres configurations restent à mesurer.

Nexus Secure Core ne remplace ni les sauvegardes, ni la supervision, ni les contrôles de sécurité spécialisés. Aucune conformité réglementaire ou certification n’est revendiquée.

## 8. Conclusion

L'ambition est de rendre les applications plus résistantes aux incidents tout en restant simples à exploiter. La valeur du projet devra être démontrée par des résultats reproductibles, une sécurité évaluée et des intégrations adaptées aux besoins réels.

---

Développé en Suisse · SwissAI-Labs
