# Contrôles `ADDS-AP-*` — protection des chemins d'attaque

Statut de ce document : `proposed`, corpus en **incubation**. Voir `../README.md`.

Ces contrôles sont **conceptuels** : ils énoncent une obligation et la forme de preuve attendue. Ils
ne prescrivent ni technologie, ni fournisseur, ni implémentation. Le statut de chaque contrôle est
porté par chaque produit, jamais par le corpus
(voir `../conventions/status-evidence-responsibilities.md`).

## Applicabilité — indexée sur les quatre capacités

Un contrôle s'applique selon les **capacités** déclarées dans `AttackPathProtection`. La matrice est
indexée sur les quatre capacités indépendantes, et non plus sur un mode unique : un service déclare
un **ensemble**, donc l'applicabilité se lit par colonne et se cumule.

| Contrôle | Aucune capacité | `CurrentStateAssessment` | `ProposedChangeSimulation` | `PostChangeValidation` | `ContinuousReduction` |
| --- | --- | --- | --- | --- | --- |
| `ADDS-AP-001` — évaluer l'exposition **actuelle** avant exécution | non applicable | **applicable** | **applicable** | non applicable | non applicable seule |
| `ADDS-AP-002` — comparer avant / après | non applicable | non applicable seule | non applicable seule | **applicable** | non applicable seule |
| `ADDS-AP-003` — fraîcheur et qualité | non applicable | **applicable** | **applicable** | **applicable** | **applicable** |
| `ADDS-AP-004` — conserver la décision | **applicable** | **applicable** | **applicable** | **applicable** | **applicable** |
| `ADDS-AP-005` — pas d'exécution directe par l'IA | **applicable** | **applicable** | **applicable** | **applicable** | **applicable** |
| `ADDS-AP-006` — protéger les données de graphe | non applicable | **applicable** | **applicable** | **applicable** | **applicable** |

Lecture des cases particulières :

- **`ADDS-AP-004` et `ADDS-AP-005` s'appliquent toujours**, y compris à un service ne déclarant
  aucune capacité : le premier parce qu'un service qui n'évalue pas doit tout de même tracer qu'il
  n'a pas évalué ; le second parce que l'interdiction d'exécution directe par une IA ne dépend
  d'aucune intégration.
- **`ADDS-AP-002` exige `PostChangeValidation`.** Aucune autre capacité ne permet de comparer un
  avant et un après : une évaluation préalable seule n'a pas d'après, et une réduction continue ne
  rattache aucune mesure à un geste précis.
- **`ADDS-AP-001` est satisfait par `CurrentStateAssessment` seul** — parce qu'il porte sur
  l'exposition **actuelle**, pas sur l'effet du changement. `ProposedChangeSimulation` apparaît dans
  la colonne applicable car elle produit elle aussi une évaluation préalable, mais elle répond à une
  question différente : **seule elle permet d'affirmer qu'un changement augmenterait l'exposition**.
  Un service qui ne la déclare pas ne peut pas prétendre avoir évalué l'effet futur du geste.
- **`ContinuousReduction` ne satisfait seule aucun contrôle par geste** (`AP-C2`). Elle relève de
  `ADDS-AP-003`, `ADDS-AP-004` et `ADDS-AP-006` parce qu'elle consomme des données de graphe, mais
  elle n'évalue jamais une action individuelle.

---

## `ADDS-AP-001` — Évaluer l'exposition actuelle avant exécution

*Renommé. L'intitulé précédent — « évaluer les nouveaux privilèges avant exécution » — décrivait un
effet futur que ce contrôle ne mesure pas. Le contrôle porte sur l'**exposition actuelle**, pas sur
l'effet du changement.*

**Obligation.** Avant d'exécuter un geste susceptible de créer, d'étendre ou de maintenir un accès
vers une zone privilégiée déclarée, le service obtient une évaluation de l'**exposition actuelle**
autour de la cible, et applique le comportement décisionnel déclaré dans son profil.

**Portée.** Tout geste dont l'effet possible inclut : une appartenance à un groupe, une délégation ou
une entrée de contrôle d'accès, une modification de propriétaire ou de droits sur un conteneur, une
modification d'attributs gouvernant l'authentification ou la délégation.

### Ce que ce contrôle mesure, et ce qu'il ne mesure pas

| | Portée réelle |
| --- | --- |
| **`CurrentStateAssessment` satisfait ce contrôle** | Il mesure l'exposition existant **aujourd'hui** autour de la cible, sur des données réellement collectées. |
| **Il ne prédit pas l'effet du changement** | Le résultat `Observed` décrit un état antérieur au geste. Il ne dit rien de l'état qui suivra. |
| **Il ne doit jamais être présenté comme une évaluation des nouveaux privilèges** | Aucune interface, aucun journal, aucune réponse ne doit laisser entendre qu'un résultat `Observed` répond à « ce geste ajoute-t-il un privilège ? ». |
| **Déterminer si un changement augmente l'exposition exige `ProposedChangeSimulation`** | C'est la seule capacité qui calcule un état hypothétique postérieur au geste, avec la certitude `Simulated`. |
| **Sans cette capacité, l'effet futur n'est pas évalué** | Un service ne déclarant pas `ProposedChangeSimulation` **ne peut pas affirmer** que l'effet futur du geste a été évalué. Il peut seulement affirmer avoir mesuré l'exposition actuelle. |

**Ce que le contrôle exige explicitement.**

1. Le changement proposé est exprimé sous une forme normalisée **avant** l'évaluation.
2. L'évaluation retourne un niveau de certitude — `Observed`, `Simulated` ou `Unknown`, **jamais
   `Verified`** — et l'horodatage de la donnée sur laquelle elle repose.
3. Le comportement appliqué est celui du profil, pas une appréciation du service, ni un avis du
   fournisseur.

**Ce que le contrôle n'exige pas.** Il n'exige pas une simulation. Une évaluation `Observed` le
satisfait — à condition que son niveau de certitude soit porté sans ambiguïté et qu'aucune
présentation ne la fasse passer pour une prédiction.

**Preuve attendue.** Pour un geste couvert, un enregistrement liant : le changement proposé, le
résultat d'évaluation avec son niveau de certitude, le comportement appliqué, et l'issue.
Contre-preuve : un geste couvert exécuté sans enregistrement d'évaluation.

**Échec.** Un geste couvert exécuté sans évaluation ; une évaluation présentée avec un niveau de
certitude supérieur à celui réellement obtenu ; **un résultat `Observed` présenté comme une évaluation
de l'effet du changement** ; un comportement appliqué différent du comportement déclaré, sans
consignation de la divergence.

---

## `ADDS-AP-002` — Comparer le graphe avant et après le changement

**Obligation.** Pour un geste couvert, une mesure d'exposition comparable est obtenue avant et après
l'exécution, après recollecte et nouvelle analyse, et l'écart est enregistré.

**Ce que le contrôle exige explicitement.**

1. La mesure utilisée avant et après est **identique** : même nom, même définition référencée, même
   version, même zone privilégiée de référence. Comparer deux mesures de définitions ou de versions
   différentes produit un artefact, pas un écart.
2. **La recollecte est postérieure au geste.** Analyser une collecte antérieure et la présenter comme
   une validation est l'erreur la plus dommageable couverte par ce contrôle.
3. La collecte **couvre la cible** du geste. Une collecte complète sur un périmètre qui exclut la
   cible ne vaut rien pour ce geste.
4. La fenêtre entre exécution et recollecte est déclarée, et l'absence d'assurance pendant cette
   fenêtre est explicite.
5. Un écart non conforme est qualifié et routé vers un responsable désigné, pas simplement
   journalisé.

**Conditions cumulatives d'un constat `Verified`** — si une seule manque, le constat est non
concluant, jamais favorable :

| # | Condition |
| --- | --- |
| 1 | La recollecte est postérieure au geste |
| 2 | Les mesures avant et après sont comparables |
| 3 | Définition et version de mesure identiques |
| 4 | La collecte couvre la cible |
| 5 | L'évaluation préalable est référencée |

**Preuve attendue.** Deux mesures horodatées de même définition et de même version, l'écart calculé,
et la trace du traitement de tout écart non conforme.

**Échec.** Conclure « conforme » sans recollecte postérieure au geste ; comparer deux mesures de
définitions différentes ; ramener un constat non concluant à un constat favorable.

---

## `ADDS-AP-003` — Vérifier la fraîcheur et la qualité des données

**Obligation.** Aucune évaluation n'est exploitée sans contrôle préalable de la fraîcheur, de la
complétude et de la couverture de la cible, contre des seuils déclarés.

**Ce que le contrôle exige explicitement.**

1. Un **seuil de fraîcheur** est déclaré par classe de geste. Un geste à effet privilégié tolère
   moins d'ancienneté qu'une lecture.
2. Une **complétude** est déclarée : périmètre attendu de la collecte, et détection d'un périmètre
   partiel.
3. Une **couverture de la cible** est vérifiée séparément de la complétude globale.
4. Le dépassement d'un seuil produit `Unknown`, jamais un résultat favorable par défaut.
5. La politique de continuité en cas de données inexploitables est **déclarée** par l'organisation, et
   appliquée telle quelle par le service. Elle ne se déduit jamais du comportement nominal.

**Preuve attendue.** Le seuil déclaré, l'horodatage de collecte réellement observé, la couverture
constatée, et la décision prise lorsque le seuil n'est pas respecté.

**Échec.** Exploiter une donnée dont l'âge n'est pas connu ; traiter une indisponibilité du
fournisseur comme une absence de risque.

---

## `ADDS-AP-004` — Conserver la décision de risque

**Obligation.** Toute évaluation et toute décision qui en découle sont conservées comme preuve, pour
la durée déclarée par le régime de gouvernance du service.

**Contenu minimal d'un enregistrement.**

| Élément | Pourquoi |
| --- | --- |
| Identifiant du changement proposé | Relier la décision au geste |
| Résultat d'évaluation + niveau de certitude + horodatage de la donnée | Rendre la décision relisible dans son contexte |
| Version du profil et version des règles évaluées | Une décision est relative à la politique du moment |
| Comportement déclaré **et** comportement effectivement appliqué | Détecter une divergence |
| Application appelante ; acteur métier d'origine **avec son niveau de vérification** ; origine de la proposition | Responsabilité, sans jamais présenter une assertion non vérifiée comme un fait |
| Identité de l'acquitteur ou de l'approbateur, si applicable | Séparation des tâches démontrable |
| Issue : exécuté, refusé, en attente, abandonné | Fermer la boucle |
| Identifiant de corrélation | Relier les segments amont et aval |

**Preuve attendue.** Un enregistrement complet pour un geste couvert, retrouvable et relisible sans
accès au système d'exécution.

**Échec.** Une décision de risque qui n'existe que dans un journal technique éphémère ; un
enregistrement qui ne permet pas de savoir quelle version de règle a été appliquée ; une assertion
amont non vérifiée consignée sans son niveau de vérification.

**Interaction avec `ADDS-AP-006`.** Cet enregistrement ne doit pas devenir une copie du graphe : il
conserve la **décision** et ses références, pas le contenu détaillé des chemins.

---

## `ADDS-AP-005` — Interdire l'exécution directe de gestes AD par l'IA

**Obligation.**

> **Toute écriture directe ou indirecte dans AD DS par une IA est non développée, non planifiée, non
> souhaitée et absente de la roadmap actuelle.**

Aucun composant d'assistance ou d'analyse fondé sur l'IA ne détient, n'emprunte, ne déclenche ni ne
pilote l'identité d'exécution qui écrit dans l'annuaire.

Ce contrôle porte l'incompatibilité structurelle `SI-01` : la configuration correspondante n'est pas
un risque assumable, elle est refusée. Aucun contrôle compensatoire ne la rétablit.

**Ce que le contrôle exige explicitement.**

1. **Aucune détention d'identité ni de secret d'écriture AD** par le composant d'assistance.
2. **Aucun emprunt, déclenchement ni pilotage** de l'identité d'exécution du service.
3. **Aucun appel d'un point d'accès exécutoire.**
4. **Aucune transformation, par l'IA elle-même, d'une proposition en geste.** La proposition est
   transmise à un acteur ou à un workflow habilité, qui décide et exécute.
5. **Sortie sous forme de proposition structurée non exécutoire**, jamais un effet.
6. **Séparation de processus et de credential** entre le composant d'assistance et le moteur
   d'exécution. La séparation est **structurelle** — une consigne donnée à un modèle n'est pas un
   contrôle.
7. **Aucun contournement de l'autorisation normale** : la proposition traverse exactement le même
   contrôle d'autorisation qu'un geste ordinaire, sans allègement, sans chemin dédié.
8. **Traitement en entrée non fiable** : une proposition d'origine IA est validée comme une entrée
   externe, y compris lorsqu'elle provient d'un composant interne.
9. **Traçabilité de l'origine** : la proposition porte son origine, sa provenance, son horodatage,
   les données sur lesquelles elle repose et son niveau de certitude — `Observed`, `Simulated` ou
   `Unknown`, jamais `Verified`, une proposition précédant l'exécution.

**Ce que l'IA peut faire.** Analyser, expliquer, proposer, et soumettre une proposition structurée
non exécutoire à un acteur ou à un workflow habilité. Ces actions correspondent aux valeurs
`Analytical`, `Explanatory` et `Proposing` de `AiAssistanceProfile`. Le régime d'approbation
applicable à la proposition relève de `GovernanceContext`.

**Ce qui n'existe nulle part, et ne doit pas être créé.** Aucun mode `AutonomousExecution`, aucun
indicateur de fonctionnalité, aucune capacité désactivée, aucun élément de roadmap prévoyant
ultérieurement une écriture par l'IA. Il n'y a rien à activer. **Toute évolution future exigerait une
nouvelle décision d'architecture explicite**, et ne peut résulter ni d'une configuration, ni d'un
incrément de code, ni d'une interprétation du présent contrôle.

**Preuve attendue.** Démonstration que le composant d'assistance ne dispose d'aucun chemin
d'authentification vers l'annuaire, et qu'un geste issu d'une proposition traverse le même contrôle
d'autorisation qu'un geste ordinaire.

**Échec.** Un composant d'assistance capable d'appeler une opération d'écriture, même via un
intermédiaire technique ; un chemin d'autorisation allégé pour les demandes issues d'une IA ; une
proposition consommée sans que son origine soit traçable.

---

## `ADDS-AP-006` — Protéger les données sensibles du graphe d'identité

**Obligation.** Les données du graphe d'identité — relations, chemins, appartenances, délégations,
identifiants de principaux — sont traitées comme des données sensibles à part entière.

**Justification.** Un graphe de chemins d'attaque est une **carte d'attaque prête à l'emploi**. Sa
divulgation est plus dommageable que celle de la plupart des données qu'il décrit.

**Ce que le contrôle exige explicitement.**

1. **Minimisation** : ne récupérer et ne conserver que ce que l'évaluation exige. Un service
   d'exécution n'a pas besoin d'une copie du graphe.
2. **Pas de propagation en clair** : les chemins détaillés ne sont ni journalisés, ni renvoyés dans
   une réponse, ni intégrés à un message d'erreur. Un identifiant de résultat et une mesure agrégée
   suffisent au consommateur.
3. **Cloisonnement de lecture** : l'accès aux résultats détaillés est restreint aux rôles qui en ont
   besoin, distinct de l'accès aux gestes.
4. **Rétention bornée et suppression effective**, déclarées.
5. **Aucune sortie vers un composant non habilité** — y compris un composant d'assistance IA, dont
   l'accès aux données de graphe doit être déclaré, borné et journalisé.

**Preuve attendue.** Politique de rétention déclarée et appliquée ; vérification qu'aucun chemin
détaillé n'apparaît dans les journaux, réponses et messages d'erreur ; matrice d'accès aux résultats
détaillés.

**Échec.** Un chemin d'attaque complet dans un message d'erreur ou un journal d'application ; une
copie du graphe conservée sans durée ni justification.

---

## Ce que ces contrôles ne couvrent pas

- La qualité intrinsèque de l'analyse du fournisseur — hors du pouvoir du service consommateur.
- La décision d'adopter un fournisseur, les zones privilégiées réelles et les seuils d'approbation —
  relèvent de l'adoption par l'organisation.
- La construction du moteur de simulation — capacité distincte, à construire, hors périmètre d'un
  service d'exécution.
