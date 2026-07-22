# Conventions — statuts, preuves, compatibilité et responsabilités

Statut de ce document : `proposed`, corpus en **incubation**. Voir `../README.md`.

Ce document fixe le vocabulaire commun utilisé par le modèle de dimensions
(`../model/service-profile-dimensions.md`) et par les contrôles (`../controls/`). Il ne décrit aucun
produit particulier.

## 1. Statuts d'un contrôle pour un service donné

| Statut | Signification |
| --- | --- |
| `not-applicable` | Le profil déclaré du service exclut ce contrôle. L'exclusion doit être justifiée par la valeur de dimension qui la produit. |
| `not-started` | Contrôle applicable, aucun travail commencé. Absence vérifiée, pas supposée. |
| `designed` | Le mécanisme est spécifié et décidé, aucun code ni configuration ne l'applique. |
| `implemented` | Le mécanisme existe et s'applique en exécution, mais aucune preuve reproductible ne le démontre. |
| `evidenced` | Le mécanisme existe **et** une preuve reproductible échouerait si le contrôle régressait. |
| `waived` | Contrôle applicable, écarté explicitement par une autorité nommée, pour une durée bornée, avec un risque accepté et enregistré. |

Règles strictes :

- `evidenced` exige une preuve **exécutable ou rejouable**, pas une affirmation.
- Un statut ne se déduit jamais d'une intention, d'une branche créée, ni d'un document rédigé.
- `waived` n'est pas un statut de conformité : c'est un risque accepté, avec date d'expiration.
- Un contrôle sans statut déclaré vaut `not-started`, jamais mieux.

## 2. Statut de contrôle et niveau de preuve du service

Le statut ci-dessus décrit **un contrôle**. La dimension `EvidenceAssuranceLevel` décrit **un
service**. Les deux se correspondent, sans se confondre : le niveau du service est borné par le
statut le plus faible parmi ses contrôles applicables.

| `EvidenceAssuranceLevel` du service | Statut minimal attendu sur les contrôles applicables |
| --- | --- |
| `Declared` | aucun — une affirmation suffit |
| `Documented` | `designed` |
| `Observed` | `implemented` |
| `Tested` | `evidenced` |
| `IndependentlyVerified` | `evidenced` + vérification par une partie distincte de celle qui a construit |
| `Unknown` | non évalué |

Cette correspondance est un **repère de lecture**, pas une règle de rejet. Un service peut déclarer
un niveau supérieur à ce que ses statuts justifient : c'est alors une déclaration inexacte à
corriger, détectable par comparaison, et non une configuration à interdire.

## 3. Formes de preuve admises

| Forme | Exemple générique | Force |
| --- | --- | --- |
| Test automatisé | test qui échoue si le contrôle régresse | forte — rejouable |
| Contrôle de pipeline | étape bloquante qui refuse une non-conformité | forte — préventive |
| Enregistrement horodaté | journal structuré, artefact d'exécution conservé | moyenne — constate, ne prévient pas |
| Attestation humaine signée | revue nominative, datée, référencée | faible — vaut par la responsabilité engagée |
| Capture d'écran, affirmation en prose | — | **non admise comme preuve** |

Une preuve doit permettre de répondre à quatre questions : **quoi** a été vérifié, **quand**, **sur
quelle version de la règle**, et **comment la rejouer**. Une preuve qui ne référence pas la version
de la règle évaluée n'est pas exploitable en audit.

## 4. Compatibilité des configurations et risque assumé

Le corpus ne décide pas du risque acceptable à la place du business. Quatre statuts, dont un seul
est refusé.

| Statut | Définition | Qui tranche | Effet sur la validation d'un profil |
| --- | --- | --- | --- |
| `Supported` | Fonctionnement nominal. | le corpus | accepté |
| `SupportedWithConditions` | Fonctionne si des conditions déclarées sont remplies. | le corpus fixe les conditions, l'organisation les remplit | accepté si les conditions sont déclarées |
| `RiskAcceptedByBusiness` | Fonctionne, risque réel, responsabilité entièrement assumée par le business. | **l'organisation seule** | accepté **uniquement** si une acceptation couvrant nommément la règle déclenchée est référencée |
| `TechnicallyIncompatible` | Ne fonctionne pas, ou détruit une frontière de sécurité non négociable. | le corpus | **refusé** |

Principe directeur : **une configuration risquée qui fonctionne n'est pas interdite par le corpus**.
Elle est déclarée, datée, bornée et assumée. Interdire ce qui fonctionne ne supprime pas la pratique ;
cela produit des profils faux et rend le risque invisible.

### 4.0 Le statut est dérivé, jamais auto-déclaré

**Le profil ne contient aucun champ de statut.** Un consommateur ne peut pas affirmer que sa
configuration est `Supported` : il déclare une configuration, et les règles du corpus — appliquées
par le validateur — en **dérivent** le statut. Faire confiance à un statut auto-déclaré reviendrait à
laisser le consommateur se noter lui-même.

| Situation | Statut dérivé |
| --- | --- |
| Aucune règle `RISK-*` déclenchée, aucune incompatibilité | `Supported` |
| Une règle `RISK-*` déclenchée **et** couverte par une acceptation la nommant | `RiskAcceptedByBusiness` |
| Une règle `RISK-*` déclenchée **sans** acceptation la couvrant | **refusé** — la configuration n'est pas assumée, elle est seulement risquée |
| Une incompatibilité structurelle `SI-*` | `TechnicallyIncompatible` — **refusé** |

### 4.1 Le bloc `riskAcceptance` et son référencement

Une acceptation de risque doit satisfaire quatre exigences, toutes vérifiées :

1. **posséder un identifiant stable** (`decisionId`), référençable ;
2. **désigner les règles ou risques précis qu'elle couvre** (`covers`), jamais une portée globale ;
3. **être référencée par la configuration concernée** (`riskAcceptanceRefs` sur le bloc de dimension
   qui porte la valeur dégradée) ;
4. **ne jamais couvrir implicitement toutes les configurations du profil** — seules les règles
   énumérées dans `covers` sont couvertes.

```yaml
riskAcceptance:
  - decisionId: RA-EXEMPLE-01              # identifiant stable
    authority: <autorité définie par l'organisation>
    approvedOn: <date d'approbation>
    expiresOn: <date d'expiration>
    riskDescription: <description du risque assumé>
    covers: [RISK-TLS-001]                 # règles précises, jamais une portée globale
    compensatingControls: [<liste>]

dimensions:
  DirectoryTransportPolicy:
    protocol: Plaintext
    riskAcceptanceRefs: [RA-EXEMPLE-01]    # la configuration référence l'acceptation
```

**Le framework générique ne fixe ni l'autorité réelle, ni la durée maximale.** Ces deux paramètres
dépendent du contexte réglementaire, contractuel et organisationnel de chaque adoptant. Le corpus
exige seulement qu'ils soient **déclarés** :

- une acceptation sans autorité nommée n'engage personne ;
- une acceptation sans date d'expiration devient permanente par simple oubli, ce qui est la façon la
  plus courante dont une dérogation temporaire devient un état de fait.

### 4.1.1 Catalogue des règles de risque

Chaque règle décrit une configuration **fonctionnelle mais risquée**. Aucune n'est interdite ; chacune
exige une acceptation qui la nomme.

| Règle | Configuration déclenchante | Bloc portant la référence |
| --- | --- | --- |
| `RISK-TLS-001` | `DirectoryTransportPolicy.protocol = Plaintext` | `DirectoryTransportPolicy` |
| `RISK-CERT-001` | `CertificateTrustPolicy.hostnameValidation = Disabled` | `CertificateTrustPolicy` |
| `RISK-CERT-002` | `CertificateTrustPolicy.revocationChecking = Disabled` | `CertificateTrustPolicy` |
| `RISK-CERT-003` | `CertificateTrustPolicy.extendedKeyUsage = NotChecked` | `CertificateTrustPolicy` |
| `RISK-CERT-004` | `CertificateTrustPolicy.revocationUnavailableBehavior = FailOpen` | `CertificateTrustPolicy` |
| `RISK-CERT-005` | `CertificateTrustPolicy.nameMatchingSource = CommonNameOnly` | `CertificateTrustPolicy` |
| `RISK-ID-001` | `ExecutionIdentityProfile = StaticCredential` avec une capacité `Privileged` | profil (contrôle sémantique) |
| `RISK-GOV-001` | `GovernanceContext = Unmanaged` avec `ExposureModel ≠ Isolated` | profil (contrôle sémantique) |

### 4.1.2 Ce que le schéma vérifie, et ce qu'il ne peut pas vérifier

Distinction à ne jamais effacer : **JSON Schema valide la forme d'un document, il ne résout pas les
références et ne compare pas deux documents.**

| Vérification | Par qui |
| --- | --- |
| Une configuration déclenchant `RISK-TLS-001`, `RISK-CERT-001` à `RISK-CERT-005` **porte** un `riskAcceptanceRefs` non vide | **JSON Schema** |
| Une acceptation possède un `decisionId`, une autorité, deux dates et un `covers` non vide | **JSON Schema** |
| Une référence **résout** vers une acceptation réellement déclarée | **validateur sémantique** |
| L'acceptation résolue **couvre** la règle exactement déclenchée | **validateur sémantique** |
| `RISK-ID-001` et `RISK-GOV-001`, qui croisent deux dimensions | **validateur sémantique** |
| `fallbackCulture` appartient à `supportedCultures` | **validateur sémantique** |

Une acceptation portant sur un **autre** risque que celui déclenché ne couvre rien : le schéma la
laisse passer parce qu'il ne sait pas lire `covers` en regard de la configuration, le validateur
sémantique la rejette. **Cette vérification ne doit jamais être présentée comme une capacité native
de JSON Schema.**

### 4.2 Les trois incompatibilités structurelles

Seules configurations refusées par le corpus. Chacune se justifie en une phrase — c'est le critère
qui distingue une interdiction d'une préférence.

| # | Configuration refusée | Pourquoi ce n'est pas un risque assumable |
| --- | --- | --- |
| `SI-01` | Une IA **détient ou déclenche directement** l'identité d'écriture dans l'annuaire. | Ce n'est pas un curseur de risque, c'est la suppression de la frontière que tout le modèle protège. Aucun contrôle compensatoire ne la rétablit. |
| `SI-02` | `PreventByPolicy` est demandé **sans capacité d'évaluation**. | Bloquer sans jamais évaluer ne produit pas une protection, mais une indisponibilité déterministe. La configuration ne fait pas ce qu'elle prétend faire. |
| `SI-03` | Une capacité d'**écriture** est déclarée **sans RWDC disponible**. | Techniquement inopérant : l'écriture échoue, ou part vers un contrôleur non choisi, hors de la trace d'audit. |

## 5. Séparation des responsabilités

Quatre rôles, à ne jamais confondre. Un même acteur peut porter plusieurs rôles, mais les artefacts
restent distincts.

| Rôle | Responsabilité | Artefact produit |
| --- | --- | --- |
| **Corpus de règles** | Définit les dimensions, les capacités, les contrôles, les schémas, les statuts autorisés et la forme des preuves. Ne connaît aucun produit ni aucun fournisseur. | Modèle, contrôles, schémas |
| **Portefeuille / adoption** | Choisit les valeurs applicables à l'organisation : fournisseur, zones privilégiées, seuils, autorité d'acceptation du risque, responsables, continuité. Ne définit pas de règle nouvelle. | Décisions d'adoption, seuils, désignations |
| **Produit** | Déclare son profil, implémente uniquement les contrôles que ce profil sélectionne, produit les preuves. Ne choisit pas la politique. | Profil déclaré, code, preuves |
| **Analyse / assistance** | Produit des évaluations, des propositions et des explications. N'exécute jamais de geste sur l'annuaire. | Propositions structurées, rapports |

Deux règles non négociables :

1. **Un produit n'invente jamais un comportement décisionnel.** Il applique le comportement que
   l'organisation a explicitement déclaré dans son profil.
2. **Un composant d'analyse ou d'assistance n'exécute jamais un geste d'administration.** Il produit
   une proposition ; l'exécution reste au produit habilité, sous une identité d'exécution distincte.

## 6. Vocabulaire des niveaux de certitude

Utilisé dans tout le corpus, et repris dans les contrats des produits.

| Niveau | Décrit | Ce qu'il ne permet **pas** d'affirmer |
| --- | --- | --- |
| `Observed` | L'**état actuel**, constaté sur des données réellement collectées, à une date donnée. | Que l'état est toujours vrai maintenant, ni ce qu'il deviendra. |
| `Simulated` | Un **état hypothétique**, calculé à partir d'un état observé. | Que le résultat réel sera identique, ni que les chemins non modélisés sont absents. |
| `Verified` | Un état constaté **après le geste et après une recollecte postérieure à celui-ci**. | Que l'état restera stable ensuite. |
| `Unknown` | Rien. Aucune donnée exploitable, ou données trop anciennes pour le seuil déclaré. | Quoi que ce soit. **`Unknown` n'est jamais favorable.** |

`Verified` est **réservé** au cas post-exécution. Toute évaluation antérieure au geste ne peut porter
que `Observed`, `Simulated` ou `Unknown`.

Une évaluation qui ne porte pas son niveau de certitude et l'horodatage de la donnée sur laquelle
elle repose est inexploitable et doit être rejetée.
