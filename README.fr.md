<h1 align="center">
  <img src="docs/figures/nexus-header.svg" width="100%" alt="Nexus Secure Core — Designed to resist. Engineered to survive." />
</h1>

**Prototype de recherche V0 · Développé en Suisse par Amador Perez · SwissAI-Labs**

[English](README.md) · [Mesures](#mesures) · [Livre blanc](docs/WHITE_PAPER_FR.md) · [Historique des essais](docs/results/HISTORIQUE.md)

# Nexus Secure Core

**Comment retirer les droits d’une application pendant que les autres continuent de travailler ?** Nexus Secure Core organise une application en *cellules*. Chaque cellule exécute une fonction avec ses propres droits. L’exploitant peut retirer l’accès d’une cellule, puis la remplacer après avoir vérifié son arrêt.

Le projet vise les entreprises qui veulent exploiter leurs applications et leurs assistants IA sur leur propre infrastructure, en gardant la maîtrise des données et des accès.

## Un atelier, deux fonctions indépendantes

Un atelier constate une hausse des rejets sur une ligne de conditionnement. L’opératrice autorise un assistant IA à consulter les relevés de maintenance. Une fois le diagnostic terminé, elle lui retire cet accès. **L’assistant reste ouvert. Sa prochaine lecture est refusée.** Pendant ce temps, le contrôle qualité détecte un sachet de 487 g, hors de la plage de 495 à 505 g, et poursuit les contrôles.

Ce scénario guide le prochain démonstrateur. Le banc a déjà exercé le retrait et la continuité avec des cellules de test. Le raccordement à un assistant IA et la simulation de la ligne constituent l’étape suivante.

## Mesures

**12 500 cellules Rust simultanées** · 18 décembre 2026 · Deux essais internes de dix secondes sur Ubuntu ARM64 virtualisé

| Cellules par passage | Lectures à temps | Confirmation durable du retrait | Mémoire des clients légers |
| ---: | ---: | ---: | ---: |
| **12 500** | **100 %** | **15,068 ms** | **−97,26 %** |
| B4 et S1 | 250 000 sur les deux passages | Une révocation sur S1 | Essai distinct à 200 clients, de Python à Rust |

Chaque cellule devait recevoir une confirmation par seconde. Au sixième tour, le banc a retiré les droits d’une cellule témoin. Dans les deux essais, la cellule indépendante a tenu tous ses créneaux de contrôle de 10 ms. Le banc a vérifié le nettoyage des 12 500 instances après chaque passage.

![Dernière confirmation des 12 500 lectures par tour. Au tour 6, B4 termine en 773,599 ms et S1 en 937,370 ms.](docs/figures/12500-fr.svg)

[Les 20 mesures par tour en CSV](docs/results/12500-rounds.csv) · [Protocole et résultats détaillés](docs/WHITE_PAPER_FR.md#mesures)

La machine virtuelle disposait de 10 vCPU et de 6 908 Mio de RAM. Huit workers partageaient avec le reste du groupe un quota équivalent à neuf cœurs. B4 sert de référence. S1 évalue un renforcement du confinement Linux.

| Mesure | B4 | S1 |
| --- | ---: | ---: |
| Lectures confirmées à temps | 125 000 / 125 000 | 125 000 / 125 000 |
| Délai de confirmation depuis le début du tour, p99 | 713,997 ms | 841,528 ms |
| Confirmation durable depuis la demande de retrait | 21,931 ms | 15,068 ms |
| Reprise de la cellule de remplacement | 29,926 ms | 43,485 ms |
| Pic mémoire du groupe | 3 157,1 Mio | 3 166,6 Mio |

Sur S1, la confirmation durable a pris moins de temps après la demande. La demande est intervenue plus tard dans le tour et la reprise a pris plus de temps. Au tour le plus long, la dernière lecture a été confirmée **62,630 ms avant l’échéance**. Il faudra répéter ces essais pour estimer la variation des délais.

## Six axes de travail

| Axe | Ce que l’entreprise pourrait faire | État du projet |
| --- | --- | --- |
| Isolation | Limiter l’accès d’une cellule aux ressources autorisées | Refus ciblés testés |
| Régénération | Remplacer une cellule arrêtée avec une nouvelle autorisation | Remplacement testé |
| Droits dynamiques | Retirer un accès pendant l’exécution | Retrait testé sous charge |
| Adaptabilité | Ajuster les ressources à la demande | Essais exploratoires, effectif fixe à 12 500 |
| Souveraineté | Garder les données et les traitements sur site | Vérification de bout en bout prévue |
| Simplicité | Administrer les droits depuis une seule interface | Démonstrateur en préparation |

## Ce que nous voulons vérifier ensuite

- **IA industrielle** — retirer l’accès à l’historique d’un atelier, puis autoriser les seuls relevés d’une machine dans la même conversation.
- **Données des PME** — permettre un accès temporaire à un dossier et montrer à l’opérateur le refus suivant son retrait.
- **Résilience** — reproduire les mesures sur des durées plus longues et vérifier le comportement des fonctions indépendantes pendant plusieurs remplacements.

La souveraineté suppose de maîtriser aussi l’hébergement du modèle, les connecteurs, les journaux, les sauvegardes et les flux sortants. La vérification de cette chaîne complète fait partie des travaux à venir.

Ce dépôt public rassemble les résultats internes et le périmètre des essais. Le code du moteur et ses mécanismes internes restent confidentiels. Le prototype est au stade de la recherche, sans certification de sécurité.

[Livre blanc public](docs/WHITE_PAPER_FR.md) · [Essais de 200 à 4 000 cellules](docs/results/HISTORIQUE.md) · [SwissAI-Labs](https://github.com/SwissAI-Labs)
