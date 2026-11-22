# Proposition stratégique et feuille de route 12 mois: plateforme data et serveur MCP pour la profession comptable

Ce dépôt public documente l'architecture, la gouvernance des données et le plan de livraison technique sur 12 mois pour un poste de Lead Data & IA au sein d'un consortium français de partage de données réunissant des réseaux d'expertise comptable et un infogérant partenaire. L'objectif consiste à convertir un entrepôt analytique hébergeant plusieurs centaines de milliers de dossiers TPE-PME en un service opérationnel d'aide à la mission de conseil facturable, sans mobiliser les collaborateurs de cabinet durant la période fiscale.

Les éléments identifiants relatifs à l'organisation cible, à ses dirigeants, aux réseaux membres, au partenaire d'infrastructure et aux données confidentielles sont anonymisés dans cette version publique.

## Contexte sectoriel et contraintes d'exécution

La profession comptable française fait face fin 2026 à une rupture dans le traitement de ses flux de données. Les référentiels annuels ouverts sur les Fichiers des Écritures Comptables (FEC) rendent caducs les simples benchmarks rétrospectifs après bilan. Dans le même temps, des équipes de production comptable délaissent les progiciels internes au profit d'outils conversationnels grand public dépourvus d'encadrement technique.

La trajectoire technique 2027 s'articule autour de contraintes réglementaires et comptables concrètes. L'entrée en vigueur simultanée du règlement ANC n° 2022-06 (suppression des comptes de transferts de charges 79, reclassement des subventions d'exploitation et produits de cession) et de la nomenclature NAF 2025 invalide les modèles de séries temporelles sur cinq ans sans tables de passage explicites. Sur le volet conformité, la décision du Conseil d'État du 13 février 2026 requalifie en données personnelles soumises au RGPD toute base pseudonymisée exposée à une réidentification indirecte par recoupement. Enfin, le déploiement des formats Factur-X et UBL combiné aux exigences de l'article 50 de l'AI Act impose la traçabilité des sources et la vérification déterministe avant toute exposition conversationnelle.

Le dispositif opérationnel prévoit l'intervention d'un Lead Data & IA unique sans développeur interne dédié. Le pilotage requiert une coordination directe avec la direction générale, les référents métiers des réseaux et l'infogérant en charge de la plateforme cloud certifiée ISO 27001 et ISO 27701.

## Présentation exécutive interactive

Le support de soutenance de 15 slides est accessible dans [index.html](./index.html), avec navigation au clavier ou à la molette et sélecteur de trois thèmes visuels.

Cette version publique donne accès en clair aux slides 1 à 4. Le contenu traite du cadrage exécutif, du diagnostic sectoriel des cabinets comptables face aux outils gratuits et au shadow AI, de la comparaison avec les approches européennes et anglo-saxonnes d'extraction MCP ou de benchmarking, ainsi que du ciblage des trois verticaux pilotes (BTP et négoce, hôtellerie-restauration et commerce spécialisé, services B2B et filière agricole) connectés au socle d'interopérabilité multi-ERP.

Les slides 5 à 15 font l'objet d'un masquage visuel et d'un caviardage cryptographique par empreintes hexadécimales SHA-256. Réservées à l'échange technique en séance d'entretien, ces onze planches détaillent le déploiement: spécification des trois POCs, grille d'arbitrage sur 100 points avec cinq critères éliminatoires, quatre couloirs d'exécution technique, sept invariants d'architecture, instrumentation des cycles de test avec contre-métriques, traitement des quatre objections issues du stress-test, matrice RACI, jalonnement trimestriel, trois plans de repli déclenchables sous 24 à 48 heures, quatre leviers de déploiement sur site et synthèse d'alignement du profil.

## Méthodologie BMad de cadrage et d'architecture

L'implémentation suit le cadre méthodologique BMad (Breakthrough Method of Agile AI-Driven Development), qui vérifie la cohérence entre contraintes métier, conception logicielle et facteurs de risque système en amont des développements.

### Audit préparatoire et cadrage exécutif

Le cadrage préalable consolide cinq axes d'analyse: rentabilité comparée de la tenue comptable et du conseil en cabinet, contraintes réglementaires (ordonnance de 1945 sur le secret professionnel, LPF art. A.47 A-1, arrêt du Conseil d'État du 13 février 2026, AI Act, Data Act et transposition NIS2), étude concurrentielle des marchés étrangers, intégration des infrastructures cloud avec le protocole MCP (spécification `2026-07-28`) et identification des points de friction d'adoption sur le terrain.

Ce diagnostic a structuré le cadrage exécutif via trois livrables successifs: un Product Brief définissant le positionnement face aux offres gratuites, une démarche Working Backwards (PRFAQ) à horizon 12 mois traitant les exigences du DPO, des associés et de l'hébergeur, puis un cahier des charges exécutif (PRD). Ce dispositif formalise une matrice de décision sur 100 points articulée autour de quatre critères (génération d'honoraires de conseil, faisabilité technique autonome, conformité réglementaire, contraintes du calendrier fiscal), adossée à cinq vetos bloquants et cinq coupe-circuits opérationnels (`KS-01` à `KS-05`).

### Architecture cible et invariants de sécurité

L'infrastructure dissocie le socle managé opéré par le partenaire tiers (AWS Europe, Snowflake et Power BI) de la couche applicative et du modèle sémantique hébergés sur le dépôt Git du consortium. Ce découplage garantit la maîtrise du code métier, facilite la réversibilité technique encadrée par le Data Act européen et plafonne les coûts d'infrastructure.

Sept invariants techniques régissent le fonctionnement du système. Côté traitement de données et modèles, `AD-01` et `AD-02` proscrivent l'exécution de calculs arithmétiques ou l'émission de requêtes SQL arbitraires par le LLM. Ils imposent la suppression physique des libellés comptables ouverts (`EcritureLib`, `CompAuxLib`, `PieceRef`) en mémoire Python dès la phase d'ingestion (`drop-at-edge`), éliminant toute donnée nominative avant écriture dans l'entrepôt.

Pour la gouvernance et la qualité des données, `AD-03` et `AD-04` implémentent une isolation stricte par cabinet sous OAuth 2.1 et vérifient le respect du secret statistique lors de chaque agrégation (`N >= 5` entités, `K >= 3` cabinets distincts, seuil de dominance sous 75%, mémoire tampon anti-différence active sur 24 heures). Ils cadrent également l'alignement rétrospectif sur cinq exercices comptables selon les nomenclatures `PCG 2025` et `NAF 2025`, le contrôle de maturité des balances par analyse du compte `473`, et le suivi de dérive statistique via `Evidently`.

Enfin, `AD-05` à `AD-07` verrouillent l'exploitation et la charge de production: hébergement exclusif des instances d'inférence en Union européenne avec traçabilité conforme à l'article 50 de l'AI Act, délégation des requêtes utilisateurs vers un miroir analytique chaud (`PostgreSQL` ou `DuckDB`) garantissant une latence inférieure à 100 millisecondes, et configuration des tableaux de bord Power BI en mode `Import`. Les connecteurs ERP sont restreints à des privilèges de lecture seule. Le support d'intégration embarque un filtre traitant au moins 80% des anomalies de format au niveau 1, doublé d'un gel des déploiements et des sollicitations opérationnelles auprès des cabinets pendant la période fiscale de février à mai.

### Gestion des risques par stress-test et capacité solo

Cinq ateliers d'élicitation contradictoire (analyse par premiers principes, revue des parties prenantes, pre-mortem, confrontation Red Team contre Blue Team et comité d'investissement) ont éprouvé le dimensionnement initial. Cet arbitrage fixe la capacité de réalisation d'un profil unique entre 130 et 141 jours de développement effectif par an, déduction faite de la gouvernance en commission et d'un support niveau 2 plafonné par contrat sous le seuil de 20%.

Trois procédures de repli activables en 24 à 48 heures cadrent les dérives critiques. En cas de blocage sur les accès administrateur du socle partenaire, l'exécution bascule sur un compte AWS dédié adossé à un stockage Parquet. Si la multiplicité des connecteurs ERP met en péril le planning du premier trimestre, le périmètre se resserre sur un composant d'ingestion ciblé avec renfort ponctuel sur la CI/CD. Enfin, un retard de déploiement de la facturation électronique sortante chez les TPE et PME déclenche un repli du module de trésorerie sur l'analyse exclusive des flux entrants fournisseurs.

## Architecture cible en quatre couloirs

La topologie d'intégration orchestre les flux depuis les ERP des cabinets vers le sas d'ingestion Python, le cluster Data Cloud managé en Europe, le serveur MCP stateless et les frontaux métier.

![Architecture cible](./architecture.png)

*Architecture cible en quatre couloirs découplés: séparation stricte entre le socle Data Cloud managé en Union européenne et la couche applicative propriétaire (sas Python drop-at-edge, modèles dbt Core versionnés, miroir analytique chaud, serveur MCP stateless à 6 outils déterministes et bouclier d'auto-diagnostic N1).*

Dans le premier couloir, un conteneur Python ingère les flux issus des API REST comptables, des passerelles d'intégration, des exports FEC et des flux `Factur-X / UBL`. Ce composant valide l'équilibre débit-crédit à 0,01 euro près, purge les libellés nominatifs à la volée et transmet les anomalies de classification aux référents locaux. Dans le deuxième couloir, `dbt Core` exécute les modèles SQL pour consolider l'historique sur 5 ans dans `CORE_NORM` et rafraîchit chaque semaine les tables `MART_BENCHMARK`, abaissant de plus de 90% les volumes scannés sous `AUTO_SUSPEND = 60` secondes. Dans le troisième couloir, un serveur `FastAPI` exploitant le SDK `mcp` (révision `2026-07-28`) expose 6 outils Pydantic en lecture seule sur le miroir local. Le service applique le secret statistique, déclenche un appel unique à un LLM hébergé en Europe (`< 4 000` tokens) et hydrate les livrables `DOCX` et `PDF` par injection directe des jetons `{{metric_id}}`, contrôlés avec 0,0% d'écart de calcul. Dans le quatrième couloir, les chefs de mission exploitent les rapports depuis une interface web avec authentification OIDC ou via Power BI en mode `Import`, tandis qu'un suivi FinOps bloque les dérives de coût unitaire par diagnostic.

## Feuille de route exécutive sur 12 mois

Le calendrier d'exécution se découpe en quatre trimestres calés sur la saisonnalité comptable. Chaque phase livre en production un incrément validé par des métriques techniques et métier quantifiables.

| Trimestre | Fenêtre et mode opératoire | Périmètre technique livré | Critère de validation |
| --- | --- | --- | --- |
| T1: Fondations souveraines | Février à mai (coulisse fiscale, zéro sollicitation terrain) | Audit technique initial, quarantaine du stock historique, bouclier d'auto-diagnostic N1, pipeline `drop-at-edge` et modèles `dbt Core` certifiant 5 ans de continuité `PCG 2025 / NAF 2025`. | Au moins 95% de flux sains sur 3 semaines, 0,00% de fuite PII, écart EBE inférieur à 0,1% et au moins 80% de rejets résolus en N1. |
| T2: Quick-Wins conseil | Juin à août (sortie de période fiscale, cohorte pilote) | Miroir analytique chaud UE (`< 100 ms`), serveur MCP stateless à 6 outils, portail web OIDC et Copilote rendez-vous bilan générant synthèses et annexes de lettre de mission (art. 151) en moins de 3 minutes. | Cohorte pilote active avec usage hebdomadaire d'au moins 70%, latence data inférieure à 3 secondes et 0,0% d'écart numérique. |
| T3: Radar e-facturation | Septembre à novembre (échéance facturation électronique PME) | Chaîne asynchrone `SQS` sur flux `Factur-X / UBL` (amorcée sur la réception fournisseurs), croisement bancaire `512`, top 10 hebdomadaire d'alertes BFR (`401/411`) et mode batch proactif avant entretien client. | Moins de 5% de faux positifs BFR, au moins 80% de rejets PA qualifiés en N1 et suivi contradictoire des avenants signés. |
| T4: Industrialisation et An 2 | Décembre à février N+1 (gel pré-fiscal avant clôtures) | Extension aux connecteurs ERP secondaires et à l'ensemble des codes sectoriels éligibles, bascule complète Power BI en mode `Import`, cockpit FinOps à quotas mensuels, test de réversibilité Data Act / NIS2 et cadrage Clean Room An 2. | Temps de préparation analytique réduit d'au moins 60%, coût inférieur à 0,15 euro par diagnostic, support N2 sous 20% et RTO sous 4 heures validé. |

## Prendre contact

Cette feuille de route structure mon approche d'un poste de Lead Data & IA en environnement réglementé, en reliant les exigences déontologiques et métier à une implémentation logicielle pragmatique en Python, SQL et MLOps orientée résultats mesurables.

La version complète non caviardée de la présentation (slides 5 à 15), les spécifications d'architecture, les ateliers de stress-test et les contrats d'interface MCP sont présentés lors d'un échange en séance. Pour demander cet accès ou convenir d'un entretien, contactez Caroline Heymes par email à [caroline.heymes@gmail.com](mailto:caroline.heymes@gmail.com), sur [LinkedIn](https://www.linkedin.com/in/caroline-heymes/) ou via [GitHub](https://github.com/caroheymes).
