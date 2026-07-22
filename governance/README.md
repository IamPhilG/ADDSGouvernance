# Gouvernance AD DS — modèle transverse de déploiement, de sécurité et de gouvernance

## Statut : corpus en incubation

**Statut : `proposed`. Aucun contenu de ce dossier n'est normatif à ce jour, et ce dossier ne confère
à ce dépôt aucune autorité normative.**

`ADDSGouvernance` est un dépôt **public embryonnaire**. Ce dossier y vit en **incubation contrôlée**,
selon quatre règles qui s'appliquent tant que le dépôt n'a pas atteint sa version `1.0.0` :

| Règle | Portée |
| --- | --- |
| Statut `proposed` | Aucun produit ne peut se déclarer conforme à ce corpus. |
| Aucune autorité normative | Le corpus décrit un framework générique, il ne fait foi pour aucune organisation. |
| Aucune donnée propre à une entreprise | Ni domaine, ni unité d'organisation, ni groupe, ni compte, ni fournisseur contractuel, ni seuil réel, ni responsable nommé. |
| Aucune extraction de gouvernance privée | Le contenu est **original**, rédigé en session. Rien n'en est issu d'un corpus privé existant. |

**`DEC-003` n'est pas modifiée.** La décision de portefeuille qui positionne ce dépôt comme outillage
d'ingestion sans autorité normative reste en vigueur telle quelle. L'incubation ne l'amende pas :
elle organise une coexistence explicite et bornée dans le temps.

### Revue formelle à la version 1.0.0

À l'atteinte de `ADDSGouvernance 1.0.0`, une revue formelle déterminera :

1. le **rôle définitif** du dépôt ;
2. son **éventuelle autorité normative** ;
3. la **frontière public / privé** applicable au corpus ;
4. le **modèle d'adoption** par les organisations ;
5. le **besoin éventuel d'amender `DEC-003`**.

Aucune de ces cinq questions n'est tranchée aujourd'hui. La décision de portefeuille correspondante
enregistre cette échéance ; elle vit dans le dépôt de portefeuille, pas ici.

### Exigé avant 1.0.0, sans bloquer le statut actuel

**Validation stricte JSON Schema 2020-12** de `schemas/service-profile.schema.json`. Le schéma
déclare ce vocabulaire, mais la vérification effectuée à ce jour repose sur un validateur draft-07 :
les mots-clés employés sont communs aux deux drafts, ce qui rend le contrôle significatif mais
approximatif.

Cette validation est **exigée avant `1.0.0`** et **ne bloque pas** le statut actuel `proposed` : un
corpus sans autorité normative, qu'aucun produit ne peut invoquer pour se déclarer conforme, n'a pas
besoin d'une validation opposable.

### Ce qui ne bloque pas ce corpus

Trois questions ouvertes concernent l'**adoption**, jamais le framework générique. Les confondre
immobiliserait le corpus sur des décisions qui ne lui appartiennent pas.

| Question ouverte | Ce qu'elle bloque réellement |
| --- | --- |
| Vérification des capacités d'une solution d'analyse de chemins d'attaque | l'adoption de cette solution et son intégration. **Pas le framework** : il ne nomme aucun produit et porte une référence opaque (`providerId`) avec un type générique. |
| Définition des zones privilégiées ; responsable d'arbitrage des écarts | le **profil d'adoption** de chaque organisation. |
| Autorité habilitée à accepter un risque ; durée maximale d'une acceptation | idem. Le corpus impose la **forme** du bloc `riskAcceptance` et laisse délibérément le **contenu** à l'organisation. |

Le framework reste complet, cohérent et déclarable sans qu'aucune de ces questions ne soit tranchée :
un service peut déclarer un ensemble de capacités vide et `providerKind: None`.

### Conception relocalisable

Pour que la revue de 1.0 reste ouverte sur toutes ses issues, ce dossier est **auto-porteur** : aucun
lien relatif ne sort de `governance/`, et aucune référence croisée vers un autre dépôt n'est exprimée
sous forme de chemin de fichier. Un déplacement du dossier n'en casse pas le contenu.

## Ce que ce dossier définit

| Élément | Fichier |
| --- | --- |
| Statuts de contrôle, formes de preuve, compatibilité, risque assumé, responsabilités, niveaux de certitude | `conventions/status-evidence-responsibilities.md` |
| Modèle conceptuel des dimensions de profil de service | `model/service-profile-dimensions.md` |
| Dimension `AttackPathProtection` — quatre capacités, comportements, limite d'assurance | `model/attack-path-protection.md` |
| Contrôles conceptuels `ADDS-AP-001` à `ADDS-AP-006` | `controls/adds-ap-controls.md` |
| Schéma machine-readable de déclaration de profil | `schemas/service-profile.schema.json` |

### Les dimensions du profil

| # | Dimension | Objet |
| --- | --- | --- |
| 1 | `SecurityAssuranceProfile` | Ce que le **business demande** |
| 2 | `EvidenceAssuranceLevel` | Ce qui est **réellement démontré** |
| 3 | `ExposureModel` | Qui peut atteindre le service |
| 4 | `DirectoryRoutingPolicy` | Découverte, exigence RWDC, cohérence, bascule, routage FSMO |
| 5 | `DirectoryTransportPolicy` | Transport, contraintes cryptographiques, authentification du client |
| 6 | `CertificateTrustPolicy` | Source de confiance, nom d'hôte, EKU, révocation |
| 7 | `ExecutionIdentityProfile` | Identité technique d'exécution |
| 8 | `EnabledCapabilities` | Gestes habilités |
| 9 | `LocalizationProfile` | Cultures, repli, invariants techniques |
| 10 | `AccessibilityTarget` | Standard, niveau, interfaces, vérification |
| 11 | `AiAssistanceProfile` | Rôle de l'assistance IA |
| 12 | `AttackPathProtection` | Capacités d'évaluation des chemins d'attaque |
| 13 | `GovernanceContext` | Régime de décision et d'approbation |

**Treize dimensions, nombre acté.** `DirectoryTransportPolicy` (5) et `CertificateTrustPolicy` (6)
sont deux dimensions distinctes et **non fusionnables** : le canal et la confiance accordée au
certificat se dégradent indépendamment l'un de l'autre, et les réunir en une échelle unique rendrait
invisibles les désactivations les plus courantes.

## Deux principes structurants

**L'écart entre exigence et preuve est visible, jamais interdit.** `SecurityAssuranceProfile` exprime
ce que le business demande ; `EvidenceAssuranceLevel` exprime ce qui est démontré. Un écart entre les
deux est la situation la plus courante en pratique : il doit être déclaré, daté et piloté. Aucune
règle du schéma ne le refuse.

**Le corpus ne décide pas du risque acceptable.** Quatre statuts de compatibilité — `Supported`,
`SupportedWithConditions`, `RiskAcceptedByBusiness`, `TechnicallyIncompatible` — dont **un seul** est
refusé par le schéma. Trois incompatibilités structurelles seulement : une IA détenant ou déclenchant
l'identité d'écriture ; un blocage par politique sans capacité d'évaluation ; une capacité d'écriture
sans contrôleur inscriptible. Tout le reste, y compris ce qui est risqué, est **déclarable et
assumable** par le business, avec autorité nommée, date et expiration.

## Ce que ce dossier ne définit pas

- **L'adoption** : fournisseur retenu, zones privilégiées réelles, seuils, autorité d'acceptation du
  risque, responsables nominatifs, durée maximale d'une acceptation. Cela relève du dépôt de
  portefeuille de l'organisation.
- **L'implémentation** : aucun contrat technique d'API, aucun code. Chaque produit définit ses
  contrats dans son propre dépôt et n'implémente que les contrôles qui le concernent.
- **Les capacités d'un produit tiers** : aucune affirmation sur ce que sait faire une solution
  externe. Les dimensions nomment des **rôles**, jamais des fonctionnalités supposées. Aucun
  fournisseur, aucune PKI, aucune autorité de certification n'est nommé nulle part dans ce dossier.

## Modèle de consommation

1. Un service AD DS **déclare** son profil : une valeur par dimension, conforme à
   `schemas/service-profile.schema.json`.
2. Ce profil **sélectionne** les contrôles applicables.
3. Le service **implémente uniquement** les contrôles sélectionnés et **produit les preuves**, dans
   son propre dépôt.
4. Le corpus ne réimplémente rien et ne détient aucune preuve : il définit les règles, les statuts
   autorisés et la forme des preuves attendues.

**Chaque dimension est obligatoire. Lorsqu'une valeur n'est pas connue, elle doit être déclarée
explicitement avec la valeur `Unknown`.** Une dimension omise n'est pas interprétée comme `Unknown` :
c'est une erreur de déclaration, rejetée par le schéma. Une valeur inconnue et une valeur non
déclarée sont deux choses différentes, et seule la première est admise.

## Statut de compatibilité — dérivé, jamais auto-déclaré

Le profil ne contient **aucun champ de statut**. `Supported`, `SupportedWithConditions`,
`RiskAcceptedByBusiness` et `TechnicallyIncompatible` sont **dérivés de la configuration** par les
règles du corpus et produits par le validateur — jamais affirmés par le consommateur. Un service ne
peut pas se déclarer `Supported` : il déclare une configuration, et le statut en découle.

Une configuration risquée est **acceptable, jamais implicite** : elle exige une acceptation de risque
qui **désigne nommément la règle couverte**. Voir `conventions/status-evidence-responsibilities.md`
pour le catalogue des règles `RISK-*` et la mécanique de référencement.

## Provenance

Contenu original rédigé le 2026-07-22 à partir d'une session de conception, puis corrigé le même jour
selon des décisions explicites. Il prolonge, sans le dupliquer, le modèle de gouvernance à sept
briques porté par la documentation de CoreAPI : les briques y classifient **une requête** ; les
dimensions décrites ici classifient **un service** et son déploiement. Les deux modèles sont
complémentaires et ne se recouvrent pas.
