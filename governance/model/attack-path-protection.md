# Dimension `AttackPathProtection`

Statut de ce document : `proposed`, corpus en **incubation**. Voir `../README.md`.

## 1. Définition métier

> **`AttackPathProtection` évalue et réduit le risque qu'un geste administratif crée, étende ou
> maintienne un chemin d'attaque vers des actifs privilégiés.**

Trois verbes, trois portées distinctes :

- **crée** — le geste introduit une relation qui n'existait pas ;
- **étend** — le geste élargit la portée ou raccourcit un chemin déjà existant ;
- **maintient** — le geste laisse subsister une relation devenue inutile, ce qui est une décision par
  omission, pas une absence de décision.

Cette dimension **ne remplace pas** le contrôle d'autorisation : un geste peut être parfaitement
autorisé et rester dangereux pour la topologie des privilèges. Les deux évaluations sont
indépendantes et cumulatives.

## 2. Quatre capacités indépendantes et combinables

Le modèle ne repose plus sur un mode unique. Quatre capacités distinctes, chacune répondant à une
question différente, chacune produisant un niveau de certitude qui lui est propre.

| Capacité | Question | Moment | Certitude produite | Ce qu'elle ne prouve pas |
| --- | --- | --- | --- | --- |
| `CurrentStateAssessment` | Quelle exposition existe **aujourd'hui** autour de cette cible ? | avant le geste | `Observed` | Rien sur l'état futur |
| `ProposedChangeSimulation` | Quelle exposition existerait **si** ce geste était appliqué ? | avant le geste | `Simulated` | Rien sur les relations que le modèle ignore |
| `PostChangeValidation` | Quelle exposition existe **réellement** maintenant ? | après exécution et recollecte | `Verified` | Rien sur la stabilité ultérieure |
| `ContinuousReduction` | Les chemins **diminuent-ils** dans le temps ? | indépendant de tout geste | agrégat | **Rien sur un geste individuel** |

Un service déclare un **ensemble** de capacités, éventuellement vide. Un ensemble vide est une
déclaration honnête : le service n'évalue pas.

### Règles de combinaison

| Règle | Énoncé | Raison |
| --- | --- | --- |
| `AP-C1` | `ProposedChangeSimulation` exige `CurrentStateAssessment`. | Une simulation sans état observé de départ n'a aucune base : elle calcule sur du vide. |
| `AP-C2` | `ContinuousReduction` ne remplace jamais l'évaluation d'un geste individuel. | Elle mesure une tendance, pas l'effet d'une action précise. Déclarée seule, elle ne satisfait aucun contrôle par geste. |
| `AP-C3` | `PreventByPolicy` exige au minimum `CurrentStateAssessment`. | Bloquer sans jamais évaluer est une indisponibilité déterministe, pas une protection — incompatibilité structurelle `SI-02`. |
| `AP-C4` | `PostChangeValidation` sans référence d'évaluation préalable reste **valide**, mais produit un constat non comparatif. | C'est une surveillance après coup, légitime ; simplement, elle ne mesure aucun écart. |

Combinaisons courantes et ce qu'elles valent réellement :

| Ensemble déclaré | Ce qui est garanti |
| --- | --- |
| *(vide)* | Rien. Déclaration honnête d'une absence. |
| `PostChangeValidation` | L'effet d'un geste finit par être constaté, sans jamais l'empêcher. |
| `CurrentStateAssessment` | Une exposition **déjà présente** est signalée avant d'agir. |
| `CurrentStateAssessment` + `PostChangeValidation` | L'écart entre l'avant et l'après est mesuré et conservé. |
| `CurrentStateAssessment` + `ProposedChangeSimulation` | L'effet probable est estimé avant d'agir, sans constat après. |
| Les trois + `ContinuousReduction` | Couverture la plus complète, sous réserve de la limite d'assurance du §5. |

## 3. Fournisseurs

Le fournisseur déclare **d'où vient l'analyse du graphe d'identité**. Il est désigné par une
**référence opaque** et un type générique :

```yaml
provider:
  providerId: <référence opaque, résolue au déploiement>
  providerKind: None | Internal | External
```

**Aucun produit n'est nommé dans le corpus.** L'énumération des fournisseurs éventuellement retenus
relève des documents d'adoption de l'organisation. Nommer un fournisseur dans un corpus générique
reviendrait à coupler le vocabulaire du modèle à un éditeur, et à laisser croire que ses capacités
sont établies.

**Aucune capacité d'un produit tiers n'est affirmée.** Ce que telle solution sait effectivement faire
— points d'accès disponibles, granularité, fraîcheur, droits requis, limites d'appel — doit être
vérifié contre la documentation de son éditeur avant tout engagement.

### Contrat minimal attendu d'un fournisseur

Exprimé en propriétés, pas en interface technique. Une propriété absente rend la capacité
correspondante indisponible.

| Propriété attendue | Sans elle |
| --- | --- |
| Exposer l'état courant du graphe en lecture, avec l'horodatage de la collecte | `CurrentStateAssessment` est impossible |
| Permettre de désigner des ensembles d'actifs comme zones privilégiées | Aucune notion d'« exposition vers » n'est calculable |
| Exposer une mesure d'exposition **nommée, référencée et versionnée** | `ADDS-AP-002` est impossible : aucune comparaison fiable |
| Exposer la fraîcheur, la complétude et la couverture de la cible | `ADDS-AP-003` est impossible |
| Permettre de relier une observation à une version de règle et à une date | Aucune preuve exploitable en audit |

La **simulation d'un état hypothétique** ne figure pas dans ce contrat minimal : c'est une capacité
distincte, à construire, et elle ne doit être présumée d'aucun fournisseur.

## 4. Comportements décisionnels

Le comportement déclare **ce que le service fait du résultat**.

| Comportement | Effet sur le geste | Trace obligatoire |
| --- | --- | --- |
| `InformOnly` | Aucun. Le geste suit son cours. | Évaluation + décision de ne rien exiger. |
| `RequireAcknowledgement` | Le geste ne part pas tant que le demandeur n'a pas accusé réception. | Évaluation + accusé, avec l'identité de l'acquitteur. |
| `RequireApproval` | Le geste ne part pas tant qu'une autorité distincte du demandeur n'a pas approuvé. | Évaluation + approbation, avec la preuve de la distinction. |
| `PreventByPolicy` | Le geste est refusé. | Évaluation + refus + règle exacte l'ayant produit. |

**Le comportement n'est jamais décidé par le service.** Il est déclaré par l'organisation dans le
profil, et appliqué tel quel.

Trois règles de sûreté :

1. **Indisponibilité du fournisseur ≠ absence de risque.** Le comportement en cas d'indisponibilité
   est une politique déclarée à part (`continuityPolicy`) ; il n'est jamais déduit du comportement
   nominal.
2. **`RequireApproval` exige une séparation réelle.** Si l'approbateur peut être le demandeur, le
   comportement effectif est `RequireAcknowledgement` et doit être déclaré comme tel.
3. **`PreventByPolicy` exige une règle citable.** Un refus qui ne peut nommer ni la règle ni le seuil
   n'est pas applicable en exploitation et sera contourné.

Un avis éventuellement produit par le fournisseur est un **avis**, jamais une instruction. Une
divergence entre cet avis et le comportement déclaré est consignée, jamais arbitrée par le service.

## 5. Limite d'assurance — distinction obligatoire

C'est la section la plus importante de ce document. Quatre choses différentes sont régulièrement
confondues, et cette confusion produit une fausse assurance.

| | **A. État actuel** | **B. Simulation** | **C. Validation après exécution** | **D. Réduction continue** |
| --- | --- | --- | --- | --- |
| Capacité | `CurrentStateAssessment` | `ProposedChangeSimulation` | `PostChangeValidation` | `ContinuousReduction` |
| Sur quoi | Le graphe tel qu'il a été collecté | Un graphe dérivé, non observé | Le graphe réellement recollecté | Une série de mesures dans le temps |
| Certitude | `Observed` | `Simulated` | `Verified` | agrégat, non attribuable à un geste |
| Requiert | Lecture du graphe | Un état observé de départ + un moteur de delta **à construire** | Recollecte postérieure au geste + nouvelle analyse | Collecte régulière |

**Règle normative** : une interrogation du graphe courant ne doit jamais être présentée — dans une
interface, un journal ou un contrat — comme une preuve de l'état futur.

### Les quatre niveaux de certitude

| Niveau | Décrit | Ne permet pas d'affirmer |
| --- | --- | --- |
| `Observed` | L'**état actuel**, sur des données réellement collectées, à une date donnée. | Que l'état est encore vrai maintenant, ni ce qu'il deviendra. |
| `Simulated` | Un **état hypothétique**, dérivé d'un état observé. | Que le résultat réel sera identique. |
| `Verified` | Un état constaté **après le geste et après recollecte**. Réservé à ce seul cas. | Que l'état restera stable ensuite. |
| `Unknown` | Rien. | Quoi que ce soit. **`Unknown` n'est jamais favorable.** |

Trois écarts en découlent, à documenter et à ne pas masquer :

- **Écart de fraîcheur** — entre la collecte et l'évaluation, le graphe réel a pu changer. Un seuil
  de fraîcheur déclaré est obligatoire (`ADDS-AP-003`).
- **Écart de modèle** — une simulation calcule sur les relations que son modèle connaît. Un chemin
  reposant sur une relation non modélisée n'apparaît pas. **Une simulation ne prouve jamais l'absence
  de chemin** ; au mieux, elle démontre la présence de ceux qu'elle sait calculer. C'est pourquoi
  tout résultat `Simulated` doit porter la version de son modèle et la liste des types de relations
  modélisés.
- **Écart d'exécution** — le geste réellement appliqué peut différer du geste évalué (échec partiel,
  effet de bord, action concurrente). Seule la validation après exécution le constate.

**Placement de la simulation** : la construction d'un delta de graphe hypothétique est une capacité
distincte, à construire, et **n'appartient pas au cœur d'un service d'exécution de gestes**. Un
service d'exécution consomme un résultat de simulation ; il ne le produit pas.

## 6. Matrice capacités × comportements

Lecture : ce que la combinaison garantit réellement, et sa validité.

| Capacités déclarées \ Comportement | `InformOnly` | `RequireAcknowledgement` | `RequireApproval` | `PreventByPolicy` |
| --- | --- | --- | --- | --- |
| *(aucune)* | Valide — aucune garantie, honnête. | **Invalide** — accuser réception de rien. | **Invalide** — approuver sans élément. | **Invalide** (`SI-02`) — blocage sans évaluation. |
| `PostChangeValidation` seule | Valide — détection après coup. | Valide — accusé après coup, le geste est déjà passé. | Dégradé — l'approbation ne peut plus empêcher le geste ; elle vaut acceptation du risque *a posteriori* et doit être nommée ainsi. | **Invalide** — rien à prévenir, le geste est exécuté. |
| `CurrentStateAssessment` | Valide — signal, aucun frein. | Valide — friction minimale, décision consciente. | Valide — décision déportée sur une autorité distincte, sur base `Observed` uniquement. | Valide **sous condition** — le refus repose sur l'état courant, jamais sur l'état futur ; règle et seuil citables. |
| `CurrentStateAssessment` + `ProposedChangeSimulation` | Valide. | Valide. | Valide — l'approbateur dispose d'une estimation, sous réserve de l'écart de modèle. | Valide **sous condition** — un refus fondé sur une simulation doit citer la version du modèle et ses limites. |
| `CurrentStateAssessment` + `PostChangeValidation` | Valide — mesure de l'écart, aucun frein. | Valide. | Valide — combinaison recommandée par défaut pour les gestes à effet privilégié. | Valide — combinaison stricte ; exige une politique de continuité explicite. |
| `ContinuousReduction` seule | Valide — pilotage de la réduction dans le temps. | Dégradé (`AP-C2`) — l'accusé ne porte sur aucun geste précis. | Dégradé (`AP-C2`) — même raison. | **Invalide** (`SI-02`) — aucun geste individuel n'est évalué. |

Colonne transverse : quel que soit le couple retenu, la trace de l'évaluation et de la décision est
obligatoire (`ADDS-AP-004`).

## 7. Séquence — évaluation avant changement

```mermaid
sequenceDiagram
    autonumber
    participant Dem as Demandeur (système appelant)
    participant Svc as Service d'exécution AD DS
    participant Prov as Fournisseur d'analyse (référence opaque)
    participant AD as Annuaire AD DS (RWDC si écriture)
    participant Pre as Journal de preuves

    Dem->>Svc: Geste demandé (autorisation déjà vérifiée)
    Svc->>Svc: Construire le changement proposé (forme normalisée)
    Svc->>Prov: Demander l'évaluation (CurrentStateAssessment)
    Prov-->>Svc: Exposition observée + horodatage de collecte + complétude + couverture de la cible
    Svc->>Svc: Contrôler la fraîcheur contre le seuil déclaré (ADDS-AP-003)
    alt Données trop anciennes, incomplètes, ou cible non couverte
        Svc-->>Dem: Certitude = Unknown + politique de continuité déclarée
        Svc->>Pre: Consigner l'indisponibilité et la décision appliquée
    else Données exploitables
        opt ProposedChangeSimulation déclarée
            Svc->>Prov: Demander la simulation (à partir de l'état observé)
            Prov-->>Svc: Exposition simulée + version de modèle + relations modélisées
        end
        Svc->>Svc: Appliquer le comportement DÉCLARÉ (jamais l'avis du fournisseur)
        alt PreventByPolicy et seuil dépassé
            Svc-->>Dem: Refus + règle et seuil cités
            Svc->>Pre: Consigner évaluation + refus
        else RequireApproval
            Svc-->>Dem: En attente d'approbation d'une autorité distincte
            Dem->>Svc: Approbation (identité distincte du demandeur)
            Svc->>AD: Exécuter le geste
            Svc->>Pre: Consigner évaluation + approbation + exécution
        else InformOnly / RequireAcknowledgement
            Svc->>AD: Exécuter le geste
            Svc->>Pre: Consigner évaluation + décision + exécution
        end
    end
```

Point d'attention : une évaluation `Observed` répond à « quelle exposition existe déjà », jamais à
« quelle exposition existera ». Un refus fondé sur elle porte sur l'état courant.

## 8. Séquence — validation après changement

```mermaid
sequenceDiagram
    autonumber
    participant Svc as Service d'exécution AD DS
    participant AD as Annuaire AD DS
    participant Col as Collecte
    participant Prov as Fournisseur d'analyse (référence opaque)
    participant Pre as Journal de preuves
    participant Resp as Responsable désigné

    Svc->>AD: Geste exécuté (executedAt)
    Svc->>Pre: Consigner l'exécution + référence d'évaluation préalable
    Note over Col: Fenêtre sans assurance — l'effet n'est pas visible immédiatement
    Col->>AD: Nouvelle collecte (postérieure au geste — condition obligatoire)
    Col->>Prov: Alimenter le graphe
    Prov->>Prov: Nouvelle analyse
    Svc->>Prov: Demander l'exposition après changement (même mesure, même version)
    Prov-->>Svc: Exposition constatée + horodatage de recollecte + couverture
    Svc->>Svc: Vérifier les cinq conditions de Verified (ADDS-AP-002)
    alt Cinq conditions réunies, écart conforme
        Svc->>Pre: Consigner Verified + écart mesuré
    else Cinq conditions réunies, écart non conforme
        Svc->>Pre: Consigner Verified + écart + qualification
        Svc->>Resp: Signaler pour arbitrage
    else Une condition manquante
        Svc->>Pre: Consigner un constat non concluant — jamais favorable
    end
```

Points d'attention :

- Entre l'exécution et la recollecte, **l'assurance est nulle**. Cette fenêtre doit être déclarée.
- La comparaison n'a de sens que si la mesure est **la même** avant et après : même nom, même
  définition, même version. Comparer deux mesures différentes produit un artefact, pas un écart.
- **La recollecte doit être postérieure au geste.** Analyser une collecte antérieure et la présenter
  comme une validation est l'erreur la plus dommageable de tout ce modèle.
- La validation après exécution ne rend pas rétroactivement l'évaluation préalable prédictive.

## 9. Ce que cette dimension n'autorise jamais

- Présenter une lecture de graphe comme une garantie d'état futur.
- Déclarer `Verified` sans recollecte postérieure au geste.
- Laisser un service décider seul du comportement à appliquer.
- Traiter l'indisponibilité du fournisseur comme un résultat favorable.
- Faire exécuter un geste d'annuaire par un composant d'analyse ou d'assistance.
- Conserver ou exposer des données de graphe au-delà de ce que `ADDS-AP-006` autorise.
