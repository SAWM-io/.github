<div align="center">

<img src="https://raw.githubusercontent.com/SAWM-io/.github/main/profile/assets/sawm-basira-flower.png" alt="SAWM &amp; Basira" width="96">

# SAWM × Basira

### La mémoire liquide pour une IA qui se souvient, s'adapte et agit.

Développez des agents spécialisés avec une continuité, un caractère évolutif et des décisions traçables.

[**Basira Cloud**](https://basira.sawm.io) · [**Documentation API**](https://basira.sawm.io/documentation) · [**SAWM**](https://sawm.io) · [**English**](https://github.com/SAWM-io/.github/blob/main/profile/README.md)

[Tests et crédits](https://github.com/SAWM-io/liquid-memory/blob/main/community/README.fr.md) · [Proposer un rapport par pull request](https://github.com/SAWM-io/liquid-memory/blob/main/community/REPORT.fr.md)

</div>

---

## Donner à l'intelligence une histoire qu'elle peut utiliser

Une organisation a besoin d'agents capables de poursuivre un travail : conserver une contrainte, retrouver une source, tenir compte d'une correction et reprendre le dossier d'un collègue autorisé.

**SAWM est notre plateforme d'agents. Basira en constitue le socle de mémoire liquide, également accessible à vos propres agents par l'API Cloud.** Ensemble, ils relient conversations, documents et événements dans un contexte qui se poursuit : ce qui était connu, ce qui a changé, la décision prise et le retour obtenu.

Ce socle apporte davantage qu'un stockage de texte : **travail spécialisé, connaissance partagée dans l'organisation, personnages d'IA évolutifs et décisions éclairées par l'expérience enregistrée.**

## Ce que votre organisation peut construire

| Domaine | Un usage concret |
|---|---|
| **Cyberdéfense agentique** | Relier les événements d'un serveur, enquêter sur une activité suspecte, proposer un confinement, appliquer les autorisations locales et vérifier le résultat. |
| **Agents métier spécialisés** | Coordonner comptabilité, audit, juridique ou IT autour de dossiers autorisés, avec leurs sources, révisions et transmissions entre collègues. |
| **Sécurité et gouvernance** | Séparer les accès par rôle et entité, partager certaines mémoires et examiner les actions enregistrées avec leurs preuves. |
| **Jeux vidéo et mondes virtuels** | Créer des PNJ qui se souviennent des rencontres, font évoluer leurs attitudes et conservent relations et engagements entre les sessions. |
| **Télécommunications et réseaux** | Explorer la livraison adaptative, le changement de chemin et la répartition de charge, avec des expériences reproductibles et des résultats mesurés. |
| **Robotique et assistants de service** | Relier observations, historique d'interaction, préférences et résultats des actions à la prochaine tâche autorisée. |
| **Commerce agentique** | Donner aux agents des outils pour rechercher, comparer, négocier et coordonner des achats en conservant les préférences et engagements pertinents. |

Ce sont des pistes d'intégration. Chaque démonstrateur précise ses fonctionnalités, les conditions testées et les raccordements nécessaires à son déploiement dans un environnement donné.

## Mémoire, caractère et contexte émotionnel

**Un caractère qui évolue a besoin d'un passé.** Un joueur qui revient doit pouvoir retrouver un personnage qui se rappelle leur rencontre précédente. Un assistant professionnel doit pouvoir conserver une préférence explicitement exprimée, puis la réviser lorsque l'utilisateur change d'avis.

Reliez la mémoire au programme qui pilote l'agent pour conserver :

- **L'identité et le caractère :** un rôle suivi, des préférences et des traits.
- **Le contexte émotionnel :** des états modélisés d'humeur, de prudence, de confiance et d'interprétation des relations.
- **L'expérience :** rencontres, réussites, échecs, corrections et leurs sources.
- **La continuité :** un comportement qui peut tenir compte de l'histoire accumulée entre les sessions.

C'est la base d'un **ressenti d'interaction plus cohérent** : ce qui se passe aujourd'hui peut compter demain. Les traits et états émotionnels sont des représentations informatiques, pas une preuve de sentiments subjectifs ni une mesure des émotions intérieures d'une personne. Le modèle et l'application déterminent leur effet sur le comportement ; le kit mémoire ne génère pas à lui seul une personnalité.

## Les technologies qui portent cette continuité

| Composant | Son rôle |
|---|---|
| **SAWM** | Les parcours d'agents, les outils et la coordination dans les autorisations de l'application. |
| **Basira** | La mémoire évolutive, l'historique, la provenance et les contextes gouvernés. |
| **TSST** | Le rappel de preuves pertinentes. |
| **ODVL** | Le reclassement de la mémoire. |

```mermaid
flowchart LR
    E[Observations et retours] --> B[Basira : histoire et provenance]
    B --> T[TSST : rappel de preuves]
    T --> O[ODVL : reclassement de la mémoire]
    O --> A[SAWM ou vos agents]
    A --> P[Outils et actions autorises]
    P --> E
```

Les corrections peuvent conserver les versions précédentes. Le rappel temporel et le flashback permettent de revenir aux preuves disponibles à une date de coupure. La provenance distingue observation, information rapportée et inférence. Les scopes et droits par entité définissent les agents autorisés à lire ou contribuer.

## Explorer les projets publics

**Claude → DeepSeek, puis l’inverse.** Une livraison passe du quai B83 au quai T57. Le modèle suivant retrouve-t-il la correction et la consigne d’origine ? [Rejouer les traces de SAWM hors ligne](https://github.com/SAWM-io/liquid-memory/blob/main/community/README.fr.md).

| Projet | Point de départ |
|---|---|
| [**Liquid Memory**](https://github.com/SAWM-io/liquid-memory) | Mondes, flashback, révisions, personnages évolutifs et intégration d'une mémoire partagée. |
| [**Cyber Defense Agentique**](https://github.com/SAWM-io/cyber-defense-agentique-sawm-basira) | Observation Linux, mémoire Cloud, décisions autorisées et résultats auditables. |
| [**SAWM Anti-Brouillage**](https://github.com/SAWM-io/sawm-anti-brouillage) | Livraison résiliente, démonstration VM vers Mac et preuves du simulateur ODVL d'origine. |
| [**SAWM Smart Réseau**](https://github.com/SAWM-io/sawm-smart-reseau) | Comparaison de la moyenne glissante et d'ODVL pour des expériences de répartition de charge. |
| [**SAWM Agent Kit**](https://github.com/SAWM-io/sawm-agent-kit) | Connexion de votre propre modèle aux outils authentifiés de SAWM. |

Les projets réseau distinguent simulation numérique, transport IP réel et intégration Cloud. Ces essais ne mesurent pas une résistance au brouillage radio physique.

## Tests et références de la communauté

Merci à celles et ceux qui ont testé un cas, vérifié des résultats ou cité nos travaux. Les liens permettent de lire chaque contribution. Une mention n’implique ni recommandation ni partenariat.

| Travail | Compte et projet |
|---|---|
| Basira Cloud | [Malena-yy](https://github.com/Malena-yy) · [OmniMemEval](https://github.com/MemTensor/OmniMemEval/pull/56#issuecomment-8248782067) |
| Vérifications de réponses et de traces publiées | [danielfullsite](https://github.com/danielfullsite) · [LongMemEval](https://github.com/xiaowu0162/LongMemEval/issues/73#issuecomment-8237338391) <br> [embervy-founder](https://github.com/embervy-founder) · [Embervy](https://github.com/Embervy-ai/embervy-benchmarks/issues/2#issuecomment-8250722142) |
|   | [PrayasPanda](https://github.com/PrayasPanda) · [Embervy Benchmarks](https://github.com/Embervy-ai/embervy-benchmarks/issues/2) <br> [ramonfaurdaniel-png](https://github.com/ramonfaurdaniel-png) · [Memora Checks / Dify](https://github.com/langgenius/dify/discussions/49430#discussioncomment-20927208) |
|   | [terracore-kr](https://github.com/terracore-kr) · [AI Memory Date Test](https://github.com/terracore-kr/ai-memory-date-test/issues/4#issuecomment-7249685907) |
| Essais connexes sur d’autres systèmes | [salahmakboul](https://github.com/salahmakboul) · [Call4Agents](https://github.com/salahmakboul/call4agents/pull/72#issuecomment-8251197648) <br> [DevAtzma](https://github.com/DevAtzma) · [Memtru / DeepEval](https://github.com/confident-ai/deepeval/discussions/4041#discussioncomment-20975601) |
|   | [TimeLayer-OS](https://github.com/TimeLayer-OS) · [TimeLayer / Microsoft Agent Framework](https://github.com/microsoft/agent-framework/discussions/10755#discussioncomment-20905189) <br> [vgudur-dev](https://github.com/vgudur-dev) · [OWASP Agent Memory Guard](https://github.com/OWASP/www-project-agent-memory-guard/discussions/247#discussioncomment-20846496) |
|   | [s78519300-creator](https://github.com/s78519300-creator) · [Agent Flight Recorder](https://github.com/s78519300-creator/agent-flight-recorder/pull/2) · [Exemples de remboursement · PR nº 4](https://github.com/s78519300-creator/agent-flight-recorder/pull/4) <br> [LucaFrancoAtlas](https://github.com/LucaFrancoAtlas) · [CrewAI](https://github.com/crewAIInc/crewAI/pull/11768#issuecomment-8278933728) |
|   | [ajmeier2](https://github.com/ajmeier2) · [MCAP / Foxglove](https://github.com/foxglove/mcap/discussions/2026#discussioncomment-20852986) <br> [recued](https://github.com/recued) · [Recued / FastMCP](https://github.com/PrefectHQ/fastmcp/discussions/7824#discussioncomment-20774532) |
| Annuaires qui référencent Basira | [dell-zhang](https://github.com/dell-zhang) · [TeleAI-UAGI/Awesome-Agent-Memory](https://github.com/TeleAI-UAGI/Awesome-Agent-Memory/blob/d66cc55cbf53ba617a1888060401c7f2d744812c/README.md#L1544-L1547) <br> [code4DB](https://github.com/code4DB) · [OpenDataBox/awesome-agent-memory](https://github.com/OpenDataBox/awesome-agent-memory/blob/27f813a331338c47ffad31153e92e10f2ed94203/README.md#L2626-L2627) |
|   | [haoruilee](https://github.com/haoruilee) · [haoruilee/awesome-agent-native-services](https://github.com/haoruilee/awesome-agent-native-services/blob/31511444c5602c3d6d4b427ed9951a0d681fabfe/README.md#L494) <br> [OlyaTi](https://github.com/OlyaTi) · [mnemoverse/awesome-agent-memory](https://github.com/mnemoverse/awesome-agent-memory/blob/5149a30675f7349d7ad6b39fb4b66814f340d2e5/README.md#L44) |
| Retours sur un produit et crédits de jeux | [JinJis](https://github.com/JinJis) · [Tiara](https://github.com/OpenAgenticFlow/tiara/issues/75) <br> [kitao](https://github.com/kitao) · [Pyxel](https://github.com/kitao/pyxel/discussions/766#discussioncomment-20748911) |
|   | [evorjh](https://github.com/evorjh) · [Amusehall](https://github.com/evorjh/awesome-games-made-with-ai/issues/31#issuecomment-8074074723) |
| Citation de résultats | [agent-memory-lab](https://github.com/agent-memory-lab) · [Agent Memory Lab](https://github.com/agent-memory-lab/agent-memory/pull/76#issuecomment-8057743083) |

[Méthodes et preuves originales](https://github.com/SAWM-io/liquid-memory/blob/main/community/README.fr.md) · [Proposer un rapport par pull request](https://github.com/SAWM-io/liquid-memory/blob/main/community/REPORT.fr.md)

## Construire avec nous

Partez d'un exemple public, raccordez **votre environnement Basira / SAWM Cloud autorisé** et évaluez-le sur votre propre activité. Conservez les secrets côté serveur, limitez les droits aux dossiers concernés et vérifiez les effets des actions.

Les dépôts publics contiennent du code d'intégration, des exemples et des preuves. Les moteurs privés SAWM, Basira, TSST et ODVL n'y sont pas distribués. Chaque dépôt précise sa licence et ses dépendances.

---

<div align="center">

**Une mémoire qui garde le fil. Une intelligence qui peut s'appuyer sur l'expérience.**

[Basira Cloud](https://basira.sawm.io) · [Développeurs](https://basira.sawm.io/documentation) · [SAWM](https://sawm.io)

Luxembourg · contact@sawm.io

</div>
