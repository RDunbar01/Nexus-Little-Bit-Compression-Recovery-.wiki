# Nexus Compression & Recovery Studio

**Version 2.7.1**

Compresser les modèles de langage pris en charge en représentations factorielles à faible nombre de bits, puis mesurer la qualité linguistique récupérable par entraînement de récupération.

**[Essayer dans le navigateur](https://rdunbar01.github.io/Nexus-Little-Bit-Compression-Recovery-/Nexus_Compression_Recovery_Studio_v2_7_Browser.html)** · [Télécharger les composants de bureau](https://github.com/RDunbar01/Nexus-Little-Bit-Compression-Recovery-/tree/main/releases/2.7.1) · [README](https://github.com/RDunbar01/Nexus-Little-Bit-Compression-Recovery-/blob/main/README.md)

Ouvrez la version d’essai pour examiner l’interface et choisissez **Check WebGPU adapter**. Aucune installation de Python n’est nécessaire. L’objectif est un premier aperçu rapide ; le chargement d’un modèle et l’exécution d’une tâche dépendent des données et de l’appareil.

Paquet natif 2.7.1 ; édition navigateur 2.7.1.

## Fonctionnalités

- Compression factorielle à faible nombre de bits à partir de modèles et de corpus locaux.
- Commandes de récupération guidée par un modèle enseignant et évaluation des modèles pris en charge.
- Parcours distincts pour WebGPU dans le navigateur et PyTorch installé.
- Journaux de progression, de durée et de diagnostic pour comparer les essais.

## Contribution technique

Une implémentation indépendante qui rend les expériences de compression et de récupération accessibles dans une interface graphique locale. Le programme d’entraînement de récupération Nexus prolonge cette démarche ; il ne reproduit pas un produit officiel Samsung.

## Pourquoi un seul fichier HTML ?

L’édition navigateur réunit l’interface, JavaScript, CSS et les noyaux WGSL dans un seul fichier HTML. Ce choix facilite les essais en ligne, le partage du lien et l’inspection, sans compilation ni CDN à l’exécution. Le fichier contient le moteur navigateur, pas les poids des modèles ni le backend PyTorch natif.

Utilisez un navigateur compatible WebGPU en HTTPS. Les requêtes réseau à l’exécution, la surveillance matérielle native et les passerelles vers un serveur local sont désactivées. L’entraînement ou l’évaluation exige des entrées prises en charge. Le backend PyTorch natif nécessite le téléchargement complet.

[Prérequis, installation et limites actuels](https://github.com/RDunbar01/Nexus-Little-Bit-Compression-Recovery-/wiki/Home.fr)

## Utilisation et attribution

Rich Dunbar / Nexus Emerging Technology. L’usage personnel ainsi que les tests et évaluations commerciaux internes sont autorisés pour les éléments appartenant à Nexus. La distribution, la modification, le déploiement en production et les autres usages commerciaux nécessitent un consentement écrit exprès. Les licences tierces et les droits déjà accordés restent inchangés. [licence](https://github.com/RDunbar01/Nexus-Little-Bit-Compression-Recovery-/blob/main/LICENSE) · [autorisation d’évaluation (en anglais)](https://github.com/RDunbar01/Nexus-Little-Bit-Compression-Recovery-/blob/main/COMMERCIAL_EVALUATION_PERMISSION.md).

---

## Documentation historique ci-dessous : ne décrit pas la version actuelle

**Le texte original ci-dessous est conservé comme documentation antérieure du projet. Ses affirmations sur la version, l’installation, l’environnement d’exécution, la licence et les performances sont historiques et ne concernent pas la version 2.7.1. Les droits de licence précédemment accordés ainsi que les licences, attributions et mentions des projets en amont restent préservés.**


# NEXUS LittleBit Compression & Recovery
### Une intelligence compacte pour les tableaux de bord interactifs et les systèmes hors ligne

> **Développé par Rich Dunbar grâce au codage assisté par l’IA et à une démarche itérative « construire, mesurer, apprendre ».**  
> Ce projet explore comment la compression extrême des modèles, un moteur d’inférence personnalisé et une récupération des capacités guidée par un modèle enseignant peuvent rendre les assistants à modèle de langage embarqués plus faciles à intégrer et à utiliser.

---

## 💡 Pourquoi j’ai lancé ce projet

L’une des raisons pour lesquelles j’ai créé NEXUS LittleBit Compression & Recovery était d’intégrer une véritable inférence de modèle de langage dans des assistants virtuels embarqués au sein de tableaux de bord HTML interactifs.

Mon travail sur les tableaux de bord combine des idées issues de Power BI et d’Excel, avec pour objectif de rendre les fonctionnalités avancées plus faciles à découvrir et à utiliser. Je voulais un assistant capable d’expliquer l’interface, d’aider les utilisateurs à comprendre ses fonctionnalités et de les guider dans des tâches telles que :

- Lire des cartes thermiques.
- Interpréter les graphiques d’avancement cumulé et de travail restant, dits « burn-up » et « burn-down ».
- Utiliser des diagrammes de Gantt et des plannings.
- Suivre les processus de gestion du changement.
- Consigner et examiner les enseignements tirés de l’expérience.
- Comprendre les risques et les catégories de mesures d’atténuation.
- Parcourir les informations archivées.

L’objectif est de proposer un assistant qui aide les utilisateurs à apprendre à se servir du tableau de bord au fil de leur utilisation.

Un modèle de langage conventionnel peut être trop volumineux pour le mode de distribution compact et autonome que je recherchais. Cela m’a conduit à étudier la possibilité de compresser fortement un petit modèle, puis de lui faire retrouver des capacités utiles grâce à un entraînement supplémentaire.

**Le résultat recherché est un assistant plus petit qui reste utile dans une application ciblée.**

---

## 🧠 La démarche : compresser, récupérer les capacités, spécialiser

```mermaid
flowchart LR
    A["SmolLM2-135M<br/>Modèle initial en Q8"] --> B["Représentation inspirée de LittleBit<br/>à moins de 1 bit par paramètre"]
    B --> C["Récupération guidée par un enseignant"]
    C --> D["Évaluation sur un jeu réservé"]
    D --> E["Spécialisation institutionnelle"]
    E --> F["Assistant pour tableau de bord ou hors ligne"]

    T["Modèle enseignant figé"] --> C
    K["Corpus de récupération sélectionnés"] --> C
    I["Corpus institutionnel approuvé"] --> E

    style B fill:#312e81,stroke:#a5b4fc,color:#ffffff
    style C fill:#164e63,stroke:#22d3ee,color:#ffffff
    style D fill:#14532d,stroke:#4ade80,color:#ffffff
    style F fill:#123456,stroke:#38bdf8,color:#ffffff
```

### La compression modifie le point de départ

Une compression extrême peut fortement dégrader les prédictions d’un modèle. L’entraînement de récupération vise ensuite à améliorer le modèle compressé, dans les limites imposées par sa représentation plus compacte.

La cible est une **représentation effective à moins de 1 bit par paramètre**, plutôt qu’un format de tenseurs conventionnel Q8, Q4 ou Q2.

Une désignation comme « Q0.89 » doit être considérée comme une appellation du projet ou une description nominale du nombre effectif de bits par paramètre, et non comme un type de quantification GGUF normalisé. Le nombre effectif de bits par paramètre doit être calculé pour le point de contrôle réellement utilisé, en précisant si les métadonnées, les facteurs d’échelle, les plongements et les autres surcoûts de stockage sont inclus.

### Un exemple de taille précédemment examiné

| Fichier | Taille du fichier |
|---|---:|
| GGUF Q8 d’origine | 144 811 360 octets |
| Point de contrôle compressé précédemment examiné | 13 664 928 octets |
| Réduction de la taille du fichier | **90,56 %** |
| Rapport de taille | **Environ 10,60 fois plus petit** |

Pour ce fichier compressé précis, le nombre effectif de bits par paramètre, calculé sur l’ensemble du fichier, est d’environ **0,81 bit par paramètre**, sur la base de 134 515 008 paramètres équivalents dans le modèle dense.

Ce point de contrôle antérieur sert d’exemple de taille. Il n’a pas été établi qu’il s’agit du même fichier que celui utilisé pour le résultat de perplexité de 284 rapporté ultérieurement.

---

## 🔧 Mon processus personnalisé de récupération avec WebGPU

Pour ce travail, j’utilise mon moteur d’inférence web personnalisé et mon processus WebGPU, sans que l’exécution de l’application de récupération nécessite llama.cpp.

La configuration d’entraînement que je rapporte est la suivante :

- **Windows 11**
- **AMD Radeon RX 7900 XT**
- **Code personnalisé d’inférence et de récupération exécuté dans le navigateur**
- **Accélération WebGPU**
- **Un modèle élève SmolLM2 compressé et un modèle enseignant**

Cette configuration réunit les expériences de compression, l’évaluation des modèles et la récupération de leurs capacités dans les outils pour navigateur que je développe.

### Une explication précise de la récupération enseignant–élève

L’implémentation de récupération examinée associe un apprentissage guidé par un enseignant à des objectifs d’entraînement de modèle de langage, notamment :

- Aligner la distribution de sortie sur celle de l’enseignant.
- Aligner certaines représentations cachées sur celles de l’enseignant.
- Apprendre à prédire les tokens cibles.

Les termes appropriés sont **distillation des connaissances** et **entraînement de récupération tenant compte de la quantification**.

L’apprentissage enseignant–élève ne constitue pas automatiquement de l’apprentissage par renforcement. Le mécanisme de récupération examiné ne met pas en œuvre d’objectif d’optimisation d’une politique fondé sur une récompense ; je ne le présente donc pas comme de l’apprentissage par renforcement, ou RL.

---

## 📉 Progrès de récupération rapportés à ce jour

Après environ **4 millions d’expositions à des tokens d’entraînement** sur ma configuration Radeon, j’ai observé une amélioration de la perplexité, passée de **plus de 3 millions à environ 284**.

| Étape | Perplexité rapportée |
|---|---:|
| Après la compression extrême initiale | **Plus de 3 000 000** |
| Après l’entraînement de récupération rapporté | **Environ 284** |

Il s’agit d’observations que je rapporte au cours du développement. Elles motivent la poursuite du travail de récupération, mais une comparaison contrôlée avant et après entraînement est nécessaire pour quantifier rigoureusement l’amélioration.

Une comparaison valide doit utiliser :

- Le même texte réservé à l’évaluation.
- Le même tokeniseur.
- Le même contexte et les mêmes positions de tokens.
- Les mêmes règles de calcul du score et de masquage.
- Des points de contrôle et des paramètres d’évaluation clairement identifiés.

**Une perplexité plus faible indique de meilleures prédictions sur les données évaluées. Elle ne suffit pas, à elle seule, à établir que le modèle récupéré retrouve les capacités plus générales du modèle d’origine.**

Le prochain objectif d’évaluation est de comparer le modèle Q8 d’origine et le modèle récupéré dans des conditions identiques, puis de tester des tâches réelles sur les tableaux de bord.

Cette expérience de récupération est distincte de l’expérience plus récente portant sur un modèle élève initialisé aléatoirement.

---

## 📚 Pourquoi la sélection des corpus compte

Ma démarche comprend la préparation de corpus de récupération compacts et ciblés, inspirés des types de contenus utilisés pour l’entraînement du modèle d’origine et complétés par des contenus propres à NEXUS.

L’idée ressemble à celle de fiches de révision concises : mettre l’accent sur les concepts importants, les structures linguistiques et les exemples pertinents au sein d’un ensemble d’entraînement de taille raisonnable.

Cette analogie décrit la stratégie pédagogique. On ne peut pas supposer qu’un corpus condensé reproduit toutes les connaissances ni toute la diversité des données d’entraînement d’origine.

Un corpus de récupération utile doit présenter :

- Des exemples clairs et exacts.
- Une diversité linguistique et thématique suffisante.
- Une déduplication et une mise en forme cohérente.
- Une couverture de l’application visée.
- Des données distinctes pour le développement et les tests.
- Une traçabilité des sources et des licences.

La génération de corpus assistée par l’IA peut aider à préparer des exemples, mais les contenus générés doivent malgré tout être vérifiés. Des erreurs répétées ou des affirmations non étayées peuvent devenir des cibles d’apprentissage.

Le modèle officiel SmolLM2-135M a été préentraîné sur **2 000 milliards de tokens**. Mon entraînement de récupération est un processus d’adaptation de bien moindre ampleur, et non une reproduction de ce préentraînement initial.

---

## 🏛️ Prochaine piste : les connaissances institutionnelles dans les poids

Je souhaite maintenant étendre l’approche enseignant–élève au-delà de la récupération des capacités générales.

Je veux entraîner le modèle sur un nouveau corpus d’informations institutionnelles approuvées afin qu’il intègre, dans ses poids, des concepts et des comportements pertinents. Les sujets possibles comprennent la terminologie de l’organisation, ses processus de travail, les fonctionnalités des tableaux de bord, les catégories de risques, les processus de changement et les enseignements tirés de l’expérience.

L’ambition est de créer un assistant compact particulièrement performant dans l’environnement auquel il est destiné.

### Un objectif qui dépasse la compression

**Je veux tester si le modèle compressé et spécialisé peut surpasser le modèle d’origine non spécialisé sur des tâches institutionnelles et de tableau de bord clairement définies.**

Il s’agit d’un objectif de recherche. Ce résultat n’a pas encore été démontré.

Une évaluation utile comparerait :

| Modèle | Ce que révèle la comparaison |
|---|---|
| Modèle Q8 d’origine | Capacités de départ |
| Modèle compressé après récupération | Récupération des capacités après compression |
| Modèle compressé entraîné sur des données institutionnelles | Apport de la spécialisation |
| Modèle Q8 entraîné sur des données institutionnelles | Origine des gains : programme d’entraînement, méthode de compression ou combinaison des deux |

La réussite doit être mesurée à l’aide de tâches inédites, en évaluant l’utilisation correcte des outils, l’exactitude factuelle, le respect des consignes et la préservation de capacités générales utiles.

### Les poids et la recherche d’informations jouent des rôles différents

L’entraînement peut influencer ce que le modèle sait et la manière dont il se comporte, mais les poids ne constituent pas une base de données exacte que l’on peut modifier de façon fiable.

Pour les données qui évoluent, les faits faisant autorité et les informations qui doivent être citées avec précision, la recherche d’informations peut rester utile en complément des connaissances du domaine acquises par entraînement.

L’entraînement sur des informations institutionnelles exige également des autorisations appropriées, un examen des enjeux de confidentialité et des protections contre la mémorisation de contenus sensibles. L’exécution hors ligne ne suffit pas, à elle seule, à garantir la conformité ni à éliminer les risques liés aux données.

---

## 🔁 Construire, mesurer, apprendre : une méthode toujours centrale

```mermaid
flowchart TD
    A["Développer une modification de compression ou de récupération"] --> B["Mesurer la taille, la perte et le comportement"]
    B --> C["Examiner les captures d’écran et les diagnostics"]
    C --> D["Tirer des enseignements des échecs et des retours"]
    D --> E["Améliorer le code ou le programme d’entraînement"]
    E --> A
    B --> F["Conserver les points de contrôle et des résultats reproductibles"]

    style A fill:#123456,stroke:#38bdf8,color:#ffffff
    style B fill:#164e63,stroke:#22d3ee,color:#ffffff
    style D fill:#312e81,stroke:#a5b4fc,color:#ffffff
    style F fill:#14532d,stroke:#4ade80,color:#ffffff
```

Le codage assisté par l’IA m’aide à mettre en œuvre les expériences et à les faire évoluer. Les captures d’écran, les journaux de diagnostic, les comparaisons entre points de contrôle et les retours des utilisateurs déterminent les priorités de l’itération suivante.

Le produit minimum viable (MVP) opérationnel constitue une base pour poursuivre les tests. Le développement doit continuer à améliorer à la fois le modèle et l’application qui l’entoure : fiabilité, commandes claires, diagnostics utiles et processus d’utilisation compréhensible.

---

## 🙏 Fondements scientifiques et crédits

### LittleBit

**Banseok Lee, Dongkyu Kim, Youngcheon You et Youngmin Kim · Samsung Research · NeurIPS 2025**

[LittleBit : quantification à très faible nombre de bits par factorisation latente](https://arxiv.org/abs/2506.13771)

LittleBit fournit les fondements scientifiques de la quantification à très faible nombre de bits par factorisation latente et de la récupération guidée par un enseignant. Sa méthode de récupération comprend une distillation des connaissances fondée sur l’alignement des distributions de sortie et des représentations cachées.

NEXUS est une **implémentation et un processus applicatif inspirés de LittleBit**. Son moteur de navigateur personnalisé, sa configuration avec un enseignant Q8 et son programme d’entraînement centré sur l’application doivent être documentés comme des choix d’implémentation, en explicitant les différences par rapport aux travaux de recherche d’origine.

### SmolLM2

**Équipe SmolLM de Hugging Face**

[SmolLM2 : quand Smol voit grand](https://arxiv.org/abs/2502.02737)  
[Fiche officielle du modèle SmolLM2-135M](https://huggingface.co/HuggingFaceTB/SmolLM2-135M)

SmolLM2 fournit l’architecture du modèle d’origine et les capacités préentraînées qui sont compressées et adaptées. Le mérite de ce modèle de base revient à ses créateurs.

Les licences applicables au modèle, aux articles et au code doivent être respectées séparément.

---

### La question de recherche

**Quelle quantité d’intelligence utile peut-on préserver, récupérer et spécialiser dans un modèle suffisamment petit pour devenir un composant pratique d’une application interactive ?**

*Rich Dunbar · NEXUS Emerging Technology*