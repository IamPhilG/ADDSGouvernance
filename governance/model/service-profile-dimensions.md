# Modèle conceptuel — les dimensions du profil de service AD DS

Statut de ce document : `proposed`, corpus en **incubation**. Voir `../README.md`.

## 1. Objet et principe

Un **profil de service** est la déclaration, par un service AD DS, d'une valeur pour chacune des
dimensions ci-dessous. Ce profil est la seule entrée qui détermine **quels contrôles s'appliquent à
ce service**.

Trois principes gouvernent le modèle :

1. **Les dimensions sont indépendantes.** Aucune valeur d'une dimension ne se déduit d'une autre.
   Toute inférence automatique entre dimensions est une erreur de modèle.
2. **Le profil classifie un service et son déploiement, pas une requête.** La classification d'une
   requête individuelle relève d'un modèle distinct, porté par chaque produit. Les deux modèles se
   complètent et ne doivent pas être fusionnés.
3. **Chaque dimension est obligatoire. Lorsqu'une valeur n'est pas connue, elle doit être déclarée
   explicitement avec la valeur `Unknown`.** Une dimension omise n'est pas interprétée comme
   `Unknown` : c'est une **erreur de déclaration**, rejetée par le schéma. Le modèle ne devine
   jamais une valeur absente, ni dans un sens favorable, ni dans un sens défavorable.

Un profil est **versionné** : toute évaluation de contrôle enregistre la version du profil et la
version des règles au moment de l'évaluation.

### Nombre de dimensions

Ce modèle porte **treize dimensions**. Ce nombre est **acté**, pas provisoire.

`DirectoryTransportPolicy` et `CertificateTrustPolicy` sont deux dimensions **distinctes et non
fusionnables** : la première décrit le canal — protocole, contraintes cryptographiques,
authentification éventuelle du client ; la seconde décrit la confiance accordée au certificat
présenté — source d'ancre, validation du nom d'hôte, EKU, révocation. Ces deux préoccupations se
désactivent indépendamment l'une de l'autre, et les fusionner en une échelle unique rendrait
invisibles les dégradations les plus courantes. La séparation est structurelle.

## 2. Vue d'ensemble

| # | Dimension | Question à laquelle elle répond | Forme |
| --- | --- | --- | --- |
| 1 | `SecurityAssuranceProfile` | Quel niveau de sécurité le **business demande-t-il** ? | énumération |
| 2 | `EvidenceAssuranceLevel` | Quelle est la **force des preuves** réellement produites ? | énumération |
| 3 | `ExposureModel` | Qui peut atteindre ce service, et depuis où ? | énumération |
| 4 | `DirectoryRoutingPolicy` | Vers quel annuaire et quel contrôleur les opérations partent-elles ? | objet |
| 5 | `DirectoryTransportPolicy` | Quel transport et quelles contraintes de canal ? | objet |
| 6 | `CertificateTrustPolicy` | Quelle confiance est accordée au certificat présenté ? | objet |
| 7 | `ExecutionIdentityProfile` | Sous quelle identité technique les gestes sont-ils exécutés ? | énumération |
| 8 | `EnabledCapabilities` | Quels gestes ce service est-il habilité à effectuer ? | ensemble |
| 9 | `LocalizationProfile` | Quelles cultures, et qu'est-ce qui reste invariant ? | objet |
| 10 | `AccessibilityTarget` | Quel niveau d'accessibilité, sur quelles interfaces ? | objet |
| 11 | `AiAssistanceProfile` | Quel rôle une assistance IA joue-t-elle ? | énumération |
| 12 | `AttackPathProtection` | Quelles capacités d'évaluation des chemins d'attaque ? | objet |
| 13 | `GovernanceContext` | Sous quel régime de décision et d'approbation ? | énumération |

---

## 3. Définition des dimensions

### 3.1 `SecurityAssuranceProfile` — ce que le business demande

**Question** : quel niveau de sécurité est **exigé**, dans le vocabulaire du métier ?

| Valeur | Signification |
| --- | --- |
| `EnterpriseStandard` | Exigence courante d'un système d'information d'entreprise. |
| `RegulatedEnvironmentStandard` | Exigence d'un environnement soumis à une réglementation sectorielle. Le référentiel applicable est déclaré par l'organisation, pas par ce corpus. |
| `DefenseStandard` | Exigence d'un environnement de défense ou assimilé. |
| `CustomerDefined` | Exigence définie contractuellement par un client, distincte des trois précédentes. La référence contractuelle est déclarée par l'organisation. |
| `Unknown` | Non évalué. N'est pas un niveau faible : c'est une absence d'information. |

Cette dimension **ne dit rien de ce qui est démontré**. Elle exprime une demande, pas un constat.

### 3.2 `EvidenceAssuranceLevel` — ce qui est réellement démontré

**Question** : quelle est la force des preuves attestant que les contrôles applicables existent et
s'appliquent ?

| Valeur | Signification | Force probante |
| --- | --- | --- |
| `Declared` | Quelqu'un l'affirme. | nulle |
| `Documented` | Le mécanisme est spécifié et décidé. Ne prouve pas qu'il s'applique. | faible |
| `Observed` | Constaté en exécution, sans reproductibilité garantie. | moyenne |
| `Tested` | Une vérification rejouable échoue si le contrôle régresse. | forte |
| `IndependentlyVerified` | `Tested` + vérification par une partie distincte de celle qui a construit. | la plus forte |
| `Unknown` | Non évalué. | nulle |

### 3.3 L'écart entre les deux — visible, jamais interdit

C'est la raison d'être de la séparation. La situation la plus fréquente en pratique — *le business
exige un niveau élevé, les preuves ne suivent pas encore* — doit être **représentable, datée et
pilotée**, jamais rejetée par le schéma.

Un modèle qui interdit cette combinaison ne supprime pas l'écart : il le rend invisible, donc jamais
réduit, et pousse à déclarer un profil faux.

| Exemple de couple | Lecture | Traitement attendu |
| --- | --- | --- |
| `DefenseStandard` / `Documented` | Exigence forte, preuves faibles | Écart majeur : à planifier et à suivre |
| `EnterpriseStandard` / `Tested` | Exigence courante, preuves solides | Situation saine |
| `RegulatedEnvironmentStandard` / `Unknown` | Exigence réglementaire, rien de mesuré | Écart maximal : priorité |
| `CustomerDefined` / `IndependentlyVerified` | Exigence contractuelle, preuves opposables | Situation la plus favorable |

Aucune règle du schéma ne rejette un couple. Le corpus **expose l'écart** ; l'organisation décide de
sa tolérance et de son échéance.

### 3.4 `ExposureModel`

**Question** : qui peut atteindre ce service et par quel chemin ?

| Valeur | Signification |
| --- | --- |
| `Isolated` | Aucun appelant externe au périmètre local. Usage de test uniquement. |
| `PrivateEnterprise` | Atteignable depuis le réseau d'entreprise, sans exposition publique. |
| `PrivilegedServiceZone` | Atteignable uniquement depuis un segment dédié aux services privilégiés, avec un chemin réseau attendu et vérifié en plus de l'autorisation applicative. |
| `ControlledDmz` | Atteignable depuis une zone tampon contrôlée, avec filtrage et médiation explicites. |
| `InternetFacingGateway` | Atteignable depuis Internet via une passerelle de médiation, jamais directement. |
| `DirectPublicExposure` | Atteignable directement depuis un réseau non maîtrisé, sans médiation. |
| `Unknown` | Non évalué. |

**L'exposition ne constitue jamais une preuve de confiance.** Un service `Isolated` n'est pas réputé
sûr, et un service `PrivilegedServiceZone` n'est pas réputé contrôlé du seul fait de son
emplacement : la zone décrit *qui peut atteindre*, jamais *ce qui est vérifié*. Toute inférence du
type « c'est interne donc c'est de confiance » est explicitement refusée par le modèle.

Pour un service `PrivilegedServiceZone`, la politique effective s'exprime toujours comme
`(autorisation valide) ET (chemin réseau attendu)` — jamais l'un sans l'autre.

### 3.5 `DirectoryRoutingPolicy`

**Question** : vers quel annuaire et quel contrôleur les opérations partent-elles ?

```yaml
DirectoryRoutingPolicy:
  discovery: SingleFixedTarget | ExplicitControllerSet | SiteAwareDiscovery | MultiForestRouted | Unknown
  discoveryScope: <périmètre déclaré : domaine, site, forêt>
  writabilityRequirement: RwdcRequired | AnyDirectoryController | Unknown
  readAfterWriteConsistency: SameControllerForTransaction | SameControllerForReadBack | EventualAcceptable | Unknown
  failover: FailClosed | NextInDeclaredSet | Rediscover | Unknown
  fsmoRouting:
    - operationClass: <classe de geste>
      requiredRole: None | PdcEmulator | RidMaster | SchemaMaster | DomainNamingMaster | InfrastructureMaster
      justification: <obligatoire dès que requiredRole ≠ None>
```

#### Pourquoi une écriture doit cibler un RWDC

Un contrôleur en lecture seule détient une réplique non inscriptible. Une écriture qui lui est
adressée ne réussit pas : elle produit un renvoi vers un contrôleur inscriptible. Selon la
bibliothèque cliente, ce renvoi est soit une erreur opaque, soit suivi silencieusement vers un
contrôleur que l'appelant n'a pas choisi. Dans le second cas, l'écriture s'exécute ailleurs que là
où la trace d'audit affirme qu'elle s'est exécutée.

L'exigence d'inscriptibilité doit donc être **déclarée et vérifiée avant l'opération**, pas découverte
par l'échec. Une capacité d'écriture déclarée sans RWDC disponible est une **incompatibilité
structurelle** (`SI-03`), pas un risque acceptable.

#### Pourquoi toutes les opérations ne doivent pas viser le PDC Emulator

L'annuaire est **multimaître** : les gestes ordinaires — utilisateurs, groupes, unités
d'organisation — n'exigent aucun rôle FSMO. Router tout le trafic vers le PDC Emulator produit
quatre effets, tous évitables :

- **goulot d'étranglement** sur un contrôleur unique, alors que la charge peut se répartir ;
- **point de défaillance unique** : son indisponibilité devient celle du service, alors que
  l'annuaire est conçu pour y survivre ;
- **latence inter-site** lorsque ce contrôleur est éloigné de l'appelant ;
- **concentration de charge sur le contrôleur le plus critique du domaine**, celui qu'on cherche
  précisément à préserver.

#### Quand un FSMO est réellement nécessaire

| Besoin réel | Rôle | Portée typique d'un service d'annuaire applicatif |
| --- | --- | --- |
| Lire l'état faisant autorité juste après un changement de mot de passe ou un verrouillage | PDC Emulator | Cas étroit, identifiable, à justifier |
| Modification du schéma | Schema Master | Hors périmètre d'un service applicatif |
| Ajout ou suppression de domaine ou de partition | Domain Naming Master | Hors périmètre |
| Épuisement du pool d'identifiants relatifs d'un contrôleur | RID Master | Indirect, jamais ciblé par un client |
| Maintenance des références inter-domaines | Infrastructure Master | Hors périmètre |

À distinguer d'un besoin bien plus fréquent : la **cohérence lecture-après-écriture**. Après une
écriture sur un contrôleur, une lecture sur un autre peut ne pas voir le changement — délai de
réplication normal. La réponse correcte est de **rester sur le même contrôleur** pour la suite de la
transaction, pas de basculer vers le PDC Emulator. Confondre les deux est précisément ce qui produit
la surcharge décrite plus haut. C'est le rôle du champ `readAfterWriteConsistency`.

#### Hors périmètre de cette dimension

La gestion des contrôleurs en lecture seule et les mécanismes de confiance Kerberos hybrides ne sont
**pas** des fonctionnalités à construire dans un service d'annuaire applicatif. Cette dimension
exprime une **exigence de ciblage**, pas une capacité de gestion de ces sujets.

### 3.6 `DirectoryTransportPolicy`

**Question** : quel transport, et sous quelles contraintes de canal ?

```yaml
DirectoryTransportPolicy:
  protocol: DirectoryOverTls | StartTlsRequired | Plaintext | Unknown
  minimumTlsVersion: <version minimale déclarée>
  cryptographicConstraints:
    allowedSignatureAlgorithms: [<liste déclarée>]
    minimumPublicKeyBits: <entier>
    allowedKeyExchangeGroups: [<liste déclarée>]
  clientAuthentication: None | CertificateBased | Unknown
  clientCredentialRef: <référence opaque, jamais un chemin ni un secret>
```

`Plaintext` reste **déclarable** : c'est ce que certains environnements exécutent réellement, et une
valeur absente du modèle est une valeur non gouvernée. Elle bascule le profil en
`RiskAcceptedByBusiness` (§4), avec acceptation nommée, datée et bornée.

L'authentification du client est **orthogonale** à la confiance accordée au serveur : c'est pourquoi
elle vit ici et non dans `CertificateTrustPolicy`. Un canal peut être fortement authentifié côté
client tout en accordant une confiance faible au serveur, et réciproquement.

Aucune suite cryptographique nommée n'est imposée : le modèle exprime des **contraintes**, que
l'organisation résout au déploiement.

### 3.7 `CertificateTrustPolicy`

**Question** : quelle confiance est accordée au certificat présenté par le serveur d'annuaire ?

```yaml
CertificateTrustPolicy:
  trustSource: SystemTrustStore | ExplicitTrustAnchors | LeafCertificatePinning | Unknown
  trustAnchorRef: <référence opaque vers les ancres, résolue au déploiement>
  chainProvidedBy: Environment | ApplicationConfiguration | Unknown
  hostnameValidation: Enforced | Disabled | Unknown
  nameMatchingSource: SubjectAlternativeNameOnly | SubjectAlternativeNameThenCommonName | CommonNameOnly | Unknown
  extendedKeyUsage: ServerAuthenticationRequired | NotChecked | Unknown
  revocationChecking: Required | BestEffort | Disabled | Unknown
  revocationUnavailableBehavior: FailClosed | FailOpen | UseCachedOnly | Unknown
```

**Pourquoi chaque axe est séparé** — chacun se désactive indépendamment des autres, et une échelle
unique rend ces désactivations invisibles :

| Axe | Pourquoi il ne peut pas être absorbé dans un niveau global |
| --- | --- |
| `trustSource` | D'où vient l'ancre acceptée. Indépendant de tout le reste. |
| `chainProvidedBy` | Une chaîne fournie par l'environnement et une chaîne embarquée dans la configuration n'ont ni le même cycle de vie ni le même propriétaire. |
| `hostnameValidation` | Contrôle le plus souvent désactivé en production, et le plus dommageable. Doit être visible **isolément**. |
| `nameMatchingSource` | Se fier au nom commun plutôt qu'au nom alternatif est une décision distincte de la validation elle-même. |
| `extendedKeyUsage` | Un certificat par ailleurs valide mais dépourvu de l'usage d'authentification serveur ne devrait pas être accepté. |
| `revocationChecking` | Vérifier ou non la révocation est une décision. |
| `revocationUnavailableBehavior` | **Que faire quand la vérification échoue** est une décision *différente* de la précédente, et bien plus lourde de conséquences. |

Trois règles :

- **Aucune autorité de certification, aucune PKI, aucun produit n'est nommé.** Les ancres sont
  désignées par une référence opaque résolue au déploiement.
- **`LeafCertificatePinning` ne doit être déclaré que si un véritable épinglage est implémenté.** Le
  déclarer sans l'implémenter produit une fausse assurance de la pire espèce : une garantie affichée
  et absente.
- Toute valeur dégradée (`Disabled`, `NotChecked`, `BestEffort`, `FailOpen`, `CommonNameOnly`)
  bascule le profil en `RiskAcceptedByBusiness` — visible, datée, bornée, jamais interdite d'office.

### 3.8 `ExecutionIdentityProfile`

**Question** : sous quelle identité technique le geste atteint-il réellement l'annuaire ?

| Valeur | Signification |
| --- | --- |
| `StaticCredential` | Compte avec secret statique connu d'un système. Toléré en amorçage, jamais en cible. |
| `ManagedServiceAccount` | Compte dont le secret est géré et tourné par l'annuaire lui-même ; jamais connu d'un humain. |
| `SeparatedByCapability` | Une identité d'exécution distincte par classe de pouvoir, credentials non partagés. |
| `JustInTimeElevated` | `SeparatedByCapability` + aucune permanence du privilège. |
| `Unknown` | Non évalué. |

Deux propriétés à ne jamais fusionner : la **modalité d'accès** (identité machine ou humaine) et la
**classe de privilège** (sensibilité de ce que l'identité peut faire). Une identité machine peut
exécuter une opération hautement privilégiée.

Règle de classification par **pouvoir maximal** : une identité capable, même occasionnellement,
d'atteindre une cible privilégiée doit être protégée en permanence au niveau de cette cible.

### 3.9 `EnabledCapabilities`

**Question** : quels gestes ce service est-il habilité à effectuer ?

Ensemble déclaré de triplets `(classe de cible, geste, portée)`, avec une classe de privilège et une
intention d'écriture.

Deux règles :

1. **Aucune inférence entre gestes.** Détenir une capacité de création n'implique jamais une capacité
   de suppression.
2. **Le pouvoir maximal de l'ensemble classifie le service entier**, pas la capacité la plus
   fréquemment utilisée. Ajouter une capacité privilégiée reclassifie le service.

Toute capacité portant `writeIntent: true` engage `SI-03` : elle exige `RwdcRequired`.

### 3.10 `LocalizationProfile`

**Question** : quelles cultures le service sert-il, et qu'est-ce qui reste invariant ?

```yaml
LocalizationProfile:
  defaultCulture: <étiquette de culture>
  supportedCultures: [<liste>]
  fallbackCulture: <étiquette de culture>
  invariantTechnicalCodes: true
  localizableHumanMessages: true
```

Cette dimension a un effet de sécurité direct, souvent négligé : la comparaison de chaînes, la
normalisation Unicode et le repliement de casse dépendent de la culture. Une règle d'unicité ou de
correspondance d'identité évaluée sous une culture non déclarée peut produire des collisions ou des
contournements.

D'où la séparation stricte portée par les deux derniers champs :

- **Codes techniques invariants** : identifiants d'annuaire, codes d'erreur, valeurs d'audit, clés de
  décision d'autorisation. Comparés sous une règle invariante, indépendante de toute culture.
  **Jamais traduits.**
- **Messages humains localisables** : tout ce qui est destiné à être lu par une personne.

`fallbackCulture` doit appartenir à `supportedCultures` : une culture de repli non supportée n'est
pas un repli.

### 3.11 `AccessibilityTarget`

**Question** : quel niveau d'accessibilité, sur quelles interfaces, et vérifié comment ?

```yaml
AccessibilityTarget:
  standard: Wcag | OtherDeclaredStandard | NotApplicable | Unknown
  standardVersion: "2.2"          # cible recommandée
  level: A | AA | AAA
  appliesTo: [<interfaces concernées>]
  verification: NotVerified | SelfAssessed | Tested | IndependentlyVerified
```

**Cible recommandée : WCAG 2.2, niveau AA.** C'est une recommandation du corpus, pas une obligation
imposée : l'organisation déclare son standard et son niveau.

`NotApplicable` reste valide pour un service sans interface humaine, mais doit alors être cohérent
avec `appliesTo` vide.

Point de sécurité : une interface qui déclenche un geste privilégié doit rester utilisable sans
dépendre d'un seul canal sensoriel. Une confirmation de risque signalée uniquement par une couleur
ou une animation n'est pas une confirmation.

### 3.12 `AiAssistanceProfile`

**Question** : quel rôle une assistance IA joue-t-elle dans ce service ?

| Valeur | Signification |
| --- | --- |
| `None` | Aucune assistance IA. |
| `Explanatory` | L'IA explique un état ou un résultat. Elle ne propose aucune action. |
| `Analytical` | L'IA analyse des données et produit des constats. Elle ne propose aucune action. |
| `Proposing` | L'IA produit et soumet une **proposition structurée non exécutoire**. |
| `Unknown` | Non évalué. |

L'énumération décrit **uniquement ce que l'IA fait**. Le régime d'approbation, lui, vit dans
`GovernanceContext` (§3.13) — il n'est pas dupliqué ici.

### Frontière actuelle de l'IA

> **Toute écriture directe ou indirecte dans AD DS par une IA est non développée, non planifiée, non
> souhaitée et absente de la roadmap actuelle.**

Cette frontière s'applique quelle que soit la valeur déclarée. Elle est portée par le contrôle
`ADDS-AP-005` et par l'incompatibilité structurelle `SI-01`.

L'IA :

1. ne **détient jamais** une identité ni un secret d'écriture AD ;
2. ne peut pas **emprunter, déclencher ni piloter** l'identité d'exécution du service ;
3. ne peut pas **appeler un point d'accès exécutoire** ;
4. ne **transforme jamais elle-même** une proposition en geste ;
5. produit **uniquement une proposition structurée non exécutoire** ;
6. **transmet** cette proposition à un acteur ou à un workflow habilité ;
7. reste **séparée par processus et par credential** du moteur d'exécution.

Deux conséquences de rédaction, délibérées :

- **Aucun mode `AutonomousExecution` n'existe** dans l'énumération. Une interdiction n'est pas une
  valeur : l'offrir dans une liste, fût-ce pour la refuser, crée un chemin là où il n'en faut aucun.
- **Aucun indicateur de fonctionnalité, aucune capacité désactivée, aucun élément de roadmap** ne
  prévoit une écriture par l'IA, à aucune échéance. Il n'y a rien à activer, rien à décommenter.

**Toute évolution future de cette frontière exigerait une nouvelle décision d'architecture
explicite.** Elle ne peut résulter ni d'une configuration, ni d'un incrément de code, ni d'une
interprétation du présent document.

Deux règles complètent la frontière :

- Toute proposition IA est traitée comme une **entrée non fiable**, y compris lorsqu'elle provient
  d'un composant interne : elle traverse exactement le même contrôle d'autorisation qu'un geste
  ordinaire, sans allègement.
- Toute proposition porte sa provenance, son horodatage, les données sur lesquelles elle repose et
  son niveau de certitude (`Observed`, `Simulated`, `Unknown` — jamais `Verified`, une proposition
  précédant l'exécution).

Deux champs rendent cette frontière déclarée plutôt qu'implicite, avec une seule valeur admissible
chacun :

```yaml
aiIdentitySeparation: ProcessAndCredentialSeparated
aiSubmissionChannel: ProposalOnly
```

### 3.13 `AttackPathProtection`

**Question** : quelles capacités d'évaluation des chemins d'attaque le service met-il en œuvre ?

Quatre capacités **indépendantes et combinables**, et non un mode unique. Définition complète,
comportements décisionnels, limite d'assurance et matrices : `attack-path-protection.md`.

```yaml
AttackPathProtection:
  capabilities: [CurrentStateAssessment, ProposedChangeSimulation, PostChangeValidation, ContinuousReduction]
  provider:
    providerId: <référence opaque>
    providerKind: None | Internal | External
  behavior: InformOnly | RequireAcknowledgement | RequireApproval | PreventByPolicy
  freshnessThresholdHours: <nombre>
  continuityPolicy: FailClosed | FailOpenWithEvidence | DeferToApproval
```

Le comportement est **déclaré par l'organisation et appliqué tel quel par le service**. Un service
qui choisirait lui-même d'informer, d'exiger une approbation ou de bloquer violerait la séparation
des responsabilités du corpus.

### 3.14 `GovernanceContext`

**Question** : sous quel régime de décision, d'approbation et de preuve le service opère-t-il ?

| Valeur | Signification |
| --- | --- |
| `Unmanaged` | Aucun régime déclaré. |
| `SelfServiceAuthorized` | Habilitation accordée en amont, à l'enregistrement du consommateur ; aucune approbation par geste. |
| `TicketBacked` | Chaque geste référence une demande enregistrée dans un système de gestion des changements. |
| `WorkflowApproved` | Chaque geste référence une approbation produite par un processus de gouvernance des identités. |
| `DualControl` | Deux autorités distinctes doivent concourir, avec liaison vérifiable entre demande et approbation. |
| `Unknown` | Non évalué. |

Le service **vérifie la présence et l'intégrité** de la preuve d'autorisation ; il ne rejoue jamais
le processus métier qui l'a produite. Un régime plus strict ne se déduit pas de la sensibilité de la
cible : il est **déclaré**.

C'est ici, et nulle part ailleurs, que vit l'exigence d'approbation humaine — y compris lorsqu'une
proposition d'origine IA est en jeu.

---

## 4. Compatibilité des configurations

Le corpus ne décide pas du risque acceptable à la place du business. Il classe les configurations en
**quatre statuts**, dont un seul est refusé par le schéma.

| Statut | Définition | Qui tranche | Effet |
| --- | --- | --- | --- |
| `Supported` | Fonctionnement nominal. | le corpus | accepté |
| `SupportedWithConditions` | Fonctionne si des conditions déclarées sont remplies. | le corpus fixe les conditions, l'organisation les remplit | accepté si les conditions sont déclarées |
| `RiskAcceptedByBusiness` | Fonctionne, risque réel, entièrement assumé par le business. | **l'organisation seule** | accepté **uniquement** si une acceptation nommant la règle déclenchée est référencée |
| `TechnicallyIncompatible` | Ne fonctionne pas, ou détruit une frontière de sécurité non négociable. | le corpus | **refusé** |

### 4.1 Statut dérivé, jamais auto-déclaré

**Le profil ne porte aucun champ de statut.** Les quatre statuts sont **dérivés de la configuration**
par les règles du corpus et produits par le validateur. Un consommateur déclare une configuration ;
il ne déclare jamais qu'elle est supportée.

### 4.2 Le bloc `riskAcceptance` et son référencement

Une acceptation de risque doit : **posséder un identifiant stable** ; **désigner les règles précises
qu'elle couvre** ; **être référencée par la configuration concernée** ; et **ne jamais couvrir
implicitement toutes les configurations du profil**.

```yaml
riskAcceptance:
  - decisionId: RA-EXEMPLE-01
    authority: <autorité définie par l'organisation>
    approvedOn: <date>
    expiresOn: <date>
    riskDescription: <description du risque assumé>
    covers: [RISK-TLS-001]                 # règles précises, jamais une portée globale
    compensatingControls: [<liste>]

dimensions:
  DirectoryTransportPolicy:
    protocol: Plaintext
    riskAcceptanceRefs: [RA-EXEMPLE-01]    # la configuration référence l'acceptation
```

Catalogue complet des règles `RISK-*`, et répartition exacte entre ce que le schéma vérifie et ce qui
relève du validateur sémantique : `../conventions/status-evidence-responsibilities.md` §4.1.1 et
§4.1.2.

**Le framework générique ne fixe ni l'autorité réelle, ni la durée maximale.** Ces deux points
relèvent de l'organisation qui adopte le corpus. Le corpus impose seulement que les deux soient
**déclarés** : une acceptation sans autorité nommée n'engage personne, et une acceptation sans date
d'expiration devient permanente par simple oubli.

**Une acceptation portant sur un autre risque que celui déclenché ne couvre rien.** Cette
vérification exige de résoudre une référence et de lire `covers` en regard de la configuration :
c'est un contrôle **sémantique**, hors de portée de JSON Schema, et il ne doit jamais être présenté
comme une capacité native de celui-ci.

### 4.3 Les trois incompatibilités structurelles

Ce sont les seules configurations refusées. Chacune se justifie en une phrase — c'est le critère qui
distingue une interdiction d'une préférence.

| # | Configuration refusée | Pourquoi ce n'est pas un risque assumable |
| --- | --- | --- |
| `SI-01` | Une IA **détient ou déclenche directement** l'identité d'écriture dans l'annuaire. | Ce n'est pas un curseur de risque, c'est la suppression de la frontière que tout le reste du modèle protège. Aucune mesure compensatoire ne la rétablit. |
| `SI-02` | `PreventByPolicy` est demandé **sans capacité d'évaluation**. | Bloquer sans jamais évaluer ne produit pas une protection mais une indisponibilité déterministe. La configuration ne fait pas ce qu'elle prétend faire. |
| `SI-03` | Une capacité d'écriture est déclarée **sans RWDC disponible**. | Techniquement inopérant : l'écriture échoue ou part vers un contrôleur non choisi, hors de la trace d'audit. |

Tout le reste — transport en clair, validation de nom d'hôte désactivée, révocation non vérifiée,
credential statique sur une capacité de délégation, régime de gouvernance absent sur un service
exposé — est **fonctionnel** et relève donc de `RiskAcceptedByBusiness`. Ces configurations ne sont
jamais interdites, mais elles ne sont pas non plus acceptées en silence : chacune exige une
acceptation de risque qui la nomme (§4.2).

---

## 5. Exemple de profil déclaré (fictif, à but d'illustration)

```yaml
profileVersion: "1.0"
service: exemple-service-annuaire
declaredOn: "2026-07-22"
dimensions:
  SecurityAssuranceProfile: EnterpriseStandard
  EvidenceAssuranceLevel: Documented          # écart assumé et visible, non interdit
  ExposureModel: PrivateEnterprise
  DirectoryRoutingPolicy:
    discovery: SingleFixedTarget
    discoveryScope: domaine-declare
    writabilityRequirement: RwdcRequired
    readAfterWriteConsistency: SameControllerForTransaction
    failover: FailClosed
    fsmoRouting:
      - operationClass: lecture-etat-apres-changement-mot-de-passe
        requiredRole: PdcEmulator
        justification: "Lecture de l'état faisant autorité immédiatement après une modification de secret."
  DirectoryTransportPolicy:
    protocol: DirectoryOverTls
    minimumTlsVersion: "1.2"
    clientAuthentication: None
  CertificateTrustPolicy:
    trustSource: ExplicitTrustAnchors
    trustAnchorRef: anchor-ref-opaque-01
    chainProvidedBy: Environment
    hostnameValidation: Enforced
    nameMatchingSource: SubjectAlternativeNameOnly
    extendedKeyUsage: ServerAuthenticationRequired
    revocationChecking: BestEffort
    revocationUnavailableBehavior: FailOpen   # déclenche RISK-CERT-004
    riskAcceptanceRefs: [RA-EXEMPLE-01]       # la configuration référence l'acceptation
  ExecutionIdentityProfile: StaticCredential
  EnabledCapabilities:
    - { targetClass: user, gesture: read, scope: racine-declaree, writeIntent: false }
    - { targetClass: user, gesture: lifecycle, scope: racine-declaree, writeIntent: true, privilegeClass: Privileged }
  LocalizationProfile:
    defaultCulture: fr-CA
    supportedCultures: [fr-CA, en-CA]
    fallbackCulture: en-CA
    invariantTechnicalCodes: true
    localizableHumanMessages: true
  AccessibilityTarget:
    standard: Wcag
    standardVersion: "2.2"
    level: AA
    appliesTo: [interface-administration]
    verification: NotVerified
  AiAssistanceProfile: None
  aiIdentitySeparation: ProcessAndCredentialSeparated
  aiSubmissionChannel: ProposalOnly
  AttackPathProtection:
    capabilities: []
    provider: { providerKind: None }
    behavior: InformOnly
    continuityPolicy: FailOpenWithEvidence
  GovernanceContext: SelfServiceAuthorized
riskAcceptance:
  - decisionId: RA-EXEMPLE-01
    authority: <autorité déclarée par l'organisation>
    approvedOn: "2026-07-22"
    expiresOn: "2027-07-22"
    riskDescription: "revocationUnavailableBehavior=FailOpen : un certificat révoqué peut être accepté si le service de révocation est injoignable."
    covers: [RISK-CERT-004]                   # règle précise couverte, jamais une portée globale
    compensatingControls: ["ancres de confiance explicites", "validation stricte du nom d'hôte"]
```

Ce profil illustre volontairement un service imparfait : preuves faibles face à l'exigence déclarée,
credential statique, acceptation d'un certificat lorsque la révocation est injoignable. **Aucune de
ces situations n'est refusée** — elles sont déclarées, datées, référencées et assumées. C'est le
comportement attendu du modèle.

Deux points à lire attentivement sur cet exemple :

- L'acceptation `RA-EXEMPLE-01` couvre `RISK-CERT-004` **et rien d'autre**. Si ce profil désactivait
  aussi la validation du nom d'hôte (`RISK-CERT-001`), cette même acceptation ne la couvrirait pas :
  il faudrait soit l'étendre explicitement, soit en déclarer une seconde.
- Le service déclare `ExecutionIdentityProfile: StaticCredential` avec une capacité `Privileged` —
  ce qui déclenche `RISK-ID-001`. Cette règle croise deux dimensions et relève donc du **validateur
  sémantique**, pas du schéma : dans un profil réel, elle exigerait elle aussi une acceptation
  dédiée.
