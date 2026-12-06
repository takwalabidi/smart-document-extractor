
<div align="center">

<img src="logo.jpeg" alt="Smart Document Extractor Logo" width="300">

# 📄 Smart Document Extractor

### Extraction intelligente d'informations à partir de pièces justificatives

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Image_Processing-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![EasyOCR](https://img.shields.io/badge/EasyOCR-OCR-00A86B?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-Llama_3.2-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-Validation-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Interface-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

![Local](https://img.shields.io/badge/Processing-Local-success?style=flat-square)
![Privacy](https://img.shields.io/badge/Data-Privacy-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

</div>

---

## 📑 Table des matières

- [Présentation](#-présentation)
- [Objectifs du projet](#-objectifs-du-projet)
- [Dataset et source des données](#-dataset-et-source-des-données)
- [Fonctionnement du pipeline](#-fonctionnement-du-pipeline)
- [Méthodologie et approche IA](#-méthodologie-et-approche-ia)
- [Bibliothèques et modèles utilisés](#-bibliothèques-et-modèles-utilisés)
- [Architecture du projet](#-architecture-du-projet)
- [Installation et configuration](#️-installation-et-configuration)
- [Exécution du projet](#️-exécution-du-projet)
- [Champs extraits](#-champs-extraits)
- [Démonstration et résultats](#-démonstration-et-résultats)
- [Protocole expérimental et évaluation](#-protocole-expérimental-et-évaluation)
- [Limites du système](#-limites-du-système)
- [Confidentialité et sécurité](#-confidentialité-et-sécurité)
- [Perspectives d'amélioration](#-perspectives-damélioration)

- [Répartition du travail & méthodologie de groupe](#-répartition-du-travail--méthodologie-de-groupe)
- [Mainteneuse du dépôt](#-mainteneuse-du-dépôt)

---

## 📌 Présentation

**Smart Document Extractor** est une application intelligente permettant d'extraire automatiquement des informations structurées à partir de documents justificatifs, notamment les cartes nationales d'identité (CIN) et les badges.

Le projet repose sur un pipeline combinant le traitement d'images, la reconnaissance optique de caractères (OCR) et un modèle de langage (LLM).

L'objectif est de transformer une image contenant des informations textuelles en données structurées au format JSON, tout en proposant une interface permettant de visualiser, vérifier et exporter les résultats.

Le système intègre cinq composants principaux :

| Composant | Technologie | Fonction |
|:---|:---|:---|
| Prétraitement | OpenCV | Amélioration de la qualité des images |
| Reconnaissance textuelle | EasyOCR | Détection et extraction du texte |
| Extraction intelligente | Ollama / Llama 3.2 | Compréhension et structuration des informations |
| Validation | Pydantic | Vérification de la structure des données |
| Interface utilisateur | Streamlit | Visualisation et export des résultats |

> **Particularité :** le modèle de langage est exécuté localement avec Ollama. Les documents et les résultats du traitement restent sur la machine de l'utilisateur.

---

## 🎯 Objectifs du projet

Les principaux objectifs sont :

- Automatiser la lecture des documents justificatifs.
- Améliorer la qualité des images avant la reconnaissance textuelle.
- Extraire automatiquement les informations pertinentes.
- Exploiter un modèle de langage pour structurer les données OCR.
- Valider les résultats à l'aide d'un schéma de données.
- Proposer une interface simple pour consulter et exporter les informations.
- Réduire les manipulations manuelles lors du traitement des documents.

---

## 📚 Dataset et source des données

### Source du dataset

Les données utilisées dans le cadre de ce projet proviennent de **Kaggle**, une plateforme de partage de jeux de données destinée aux projets de science des données et d'intelligence artificielle.

| Caractéristique | Description |
|:---|:---|
| Plateforme | Kaggle |
| Source | [https://www.kaggle.com/datasets/appenlimited/ocr-image-data-of-french-document-type] |
| Type de données | Images de documents |
| Formats | JPG, JPEG, PNG |
| Utilisation | Tests du pipeline de traitement et d'extraction |

### Description des données

Le dataset contient des images de documents servant d'entrées au système.

Ces images sont utilisées pour tester les différentes étapes du pipeline, depuis l'amélioration de leur qualité jusqu'à l'extraction des informations structurées.

### Répartition des données



| Catégorie | Nombre d'images | Part du jeu de test |
|:---|---:|---:|
| Cartes nationales d'identité (CIN) | 5 | 50 % |
| Badges | 5 | 50 % |
| **Total** | **10** | **100 %** |

---

## 🔄 Fonctionnement du pipeline

Le système suit une architecture séquentielle composée de plusieurs étapes.

```mermaid
flowchart TD
    A["📁 Document d'entrée"]
    B["🖼️ Prétraitement<br/>OpenCV + CLAHE"]
    C["🔍 Reconnaissance OCR<br/>EasyOCR"]
    D["🤖 Extraction intelligente<br/>Llama 3.2 via Ollama"]
    E["✅ Validation<br/>Pydantic"]
    F["📊 Résultat structuré<br/>JSON / CSV"]
    G["🌐 Interface utilisateur<br/>Streamlit"]

    style A fill:#E3F2FD,stroke:#1976D2,color:#0D47A1
    style B fill:#EDE7F6,stroke:#5E35B1,color:#311B92
    style C fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20
    style D fill:#FFF3E0,stroke:#EF6C00,color:#E65100
    style E fill:#FCE4EC,stroke:#C2185B,color:#880E4F
    style F fill:#E0F7FA,stroke:#00838F,color:#006064
    style G fill:#E0F5EA,stroke:#00838F,color:#006073

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

### Description des étapes

| Étape | Description | Résultat |
|:---|:---|:---|
| 1. Entrée | Importation d'un document | Image originale |
| 2. Prétraitement | Amélioration de l'image avec OpenCV | Image traitée |
| 3. OCR | Reconnaissance du texte avec EasyOCR | Texte brut |
| 4. Extraction IA | Analyse du texte avec Llama 3.2 | Données structurées |
| 5. Validation | Vérification avec Pydantic | Objet validé |
| 6. Export | Génération des résultats | JSON / CSV |

---

## 🤖 Méthodologie et approche IA

Cette section décrit les méthodes et les modèles utilisés dans le système.

### 1. Prétraitement des images — OpenCV

Avant la reconnaissance textuelle, les images subissent une étape de prétraitement afin d'améliorer leur qualité.

Les opérations appliquées sont :

- Conversion en niveaux de gris.
- Amélioration locale du contraste à l'aide de CLAHE (*Contrast Limited Adaptive Histogram Equalization*).
- Préparation des images pour faciliter la reconnaissance du texte.

**Méthode utilisée :** CLAHE.

Cette technique permet d'améliorer le contraste local tout en limitant l'amplification excessive du bruit.

### 2. Reconnaissance optique de caractères — EasyOCR

EasyOCR est utilisé pour détecter les zones contenant du texte et reconnaître les caractères présents dans les documents.

Le moteur OCR fournit :

- Le texte reconnu.
- Les coordonnées des zones de texte détectées.
- Les scores de confiance associés aux détections.

EasyOCR repose sur des modèles de reconnaissance préentraînés. Aucun entraînement spécifique du moteur OCR n'est effectué dans ce projet.

### 3. Extraction intelligente — Llama 3.2

La partie intelligence artificielle repose sur un modèle de langage préentraîné : **Llama 3.2**, exécuté localement à travers Ollama.

Le texte obtenu après l'étape OCR est transmis au modèle accompagné d'un prompt précisant les informations à identifier.

Le modèle analyse le contenu et génère une réponse structurée au format JSON.

Les informations recherchées sont :

- Nom.
- Prénom.
- Date.
- Numéro du document.
- Organisme émetteur.



### 4. Validation des données — Pydantic

Après la génération du JSON, Pydantic intervient pour vérifier la conformité des données avec le schéma défini.

La validation porte notamment sur :

- La présence des champs attendus.
- Le respect des types de données.
- La structure de l'objet JSON.

Cette étape permet de limiter les erreurs de format et de garantir une sortie conforme au modèle de données attendu.

---

## 🧰 Bibliothèques et modèles utilisés

### Bibliothèques Python

| Bibliothèque | Utilisation |
|:---|:---|
| OpenCV | Traitement et amélioration des images |
| EasyOCR | Détection et reconnaissance du texte |
| Pydantic | Validation des données |
| Streamlit | Création de l'interface utilisateur |
| Pandas | Manipulation et export des données (si utilisé) |
| NumPy | Manipulation des tableaux numériques (si utilisé) |

### Modèles et méthodes

| Élément | Modèle / Méthode | Rôle |
|:---|:---|:---|
| Prétraitement | CLAHE | Amélioration du contraste |
| OCR | Modèles préentraînés EasyOCR | Reconnaissance du texte |
| LLM | Llama 3.2 | Compréhension et extraction |
| Validation | Pydantic | Contrôle de la structure JSON |

### Environnement technique

- Langage : Python 3.10+
- Environnement de développement : Visual Studio Code
- Exécution du LLM : Ollama
- Interface : Streamlit
- Gestion des dépendances : pip et requirements.txt

---


## 🗂️ Architecture du projet

```text
smart-document-extractor/
│
├── data/
│   ├── ground_truth.json     # Vérité terrain créée manuellement (ignoré par Git)
│   └── Documents sources     # Ignorés par Git
│
├── outputs/
│   ├── cleaned_images/
│   ├── ocr_visualisations/
│   ├── ocr_resultats.txt
│   └── extracteur/
│       ├── cin/
│       └── badges/
│
├── docs/
│   └── images/
│       ├── interface.png
│       ├── document_original.png
│       ├── preprocessing.png
│       ├── ocr_result.png
│       ├── llm_result.png
│       └── final_result.png
│
├── src/
│   ├── preprocessor.py
│   ├── ocr_engine.py
│   └── llm_extractor.py
│
├── test.py
├── app.py
├── requirements.txt
├── .gitignore
└── README.md


```

### Description des modules

| Fichier | Responsabilité |
|:---|:---|
| `preprocessor.py` | Prétraitement des images avec OpenCV |
| `ocr_engine.py` | Extraction du texte avec EasyOCR |
| `llm_extractor.py` | Extraction structurée avec Ollama et validation Pydantic |
| `app.py` | Interface utilisateur Streamlit |
| `test.py` | Évaluation automatique des extractions par rapport à la vérité terrain |
| `requirements.txt` | Liste des dépendances Python |

---

## ⚙️ Installation et configuration

### 1. Cloner le dépôt

```bash
git clone https://github.com/takwalabidi/smart-document-extractor.git

cd smart-document-extractor
```

### 2. Créer un environnement virtuel

```bash
python -m venv .venv
```

### 3. Activer l'environnement

**Windows (PowerShell)**

```powershell
.venv\Scripts\activate
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

### 4. Installer les dépendances

```bash
pip install -r requirements.txt
```

### 5. Installer et configurer Ollama

Télécharger Ollama depuis :

https://ollama.com

Télécharger ensuite le modèle Llama 3.2 :

```bash
ollama pull llama3.2
```

Vérifier que le modèle est disponible :

```bash
ollama list
```

---

## ▶️ Exécution du projet

### Étape 1 — Prétraitement

```bash
python src/preprocessor.py
```

Les images traitées sont enregistrées dans `outputs/cleaned_images/`.

### Étape 2 — Reconnaissance OCR

```bash
python src/ocr_engine.py
```

Le texte reconnu et les visualisations sont enregistrés dans le dossier `outputs/`.

### Étape 3 — Extraction intelligente

```bash
python src/llm_extractor.py
```

Le texte OCR est transmis au modèle Llama 3.2 afin d'obtenir les informations structurées.

Les résultats JSON sont enregistrés dans les dossiers correspondants.

### Étape 4 — Lancement de l'application

```bash
streamlit run app.py
```

L'utilisateur peut alors importer un document, lancer le traitement, consulter les résultats et exporter les informations extraites.

---

## 🧾 Champs extraits

Chaque document traité produit une structure contenant cinq champs principaux.

| Champ | Description | Exemple |
|:---|:---|:---|
| `nom` | Nom de famille |FAUCHER |
| `prenom` | Prénom | NICOLAS |
| `date` | Date pertinente du document | 07.11.1980 |
| `numero_document` | Numéro de document ou référence | 050463202752|
| `organisme_emetteur` | Autorité émettrice | RÉPUBLIQUE FRANÇAISE |

### Exemple de sortie JSON

```json
{
  "nom": "FAUCHER",
  "prenom": "NICOLAS",
  "date": "07.11.1980",
  "numero_document": "050463202752",
  "organisme_emetteur": "RÉPUBLIQUE FRANÇAISE"
}
```

*Exemple illustratif de la structure attendue.*

---

## 📸 Démonstration et résultats

Cette section présente les principales étapes du traitement à travers des captures d'écran de l'application et des résultats obtenus.

### 1. Document original

Exemple d'un document utilisé comme entrée du système.

<div align="center">

<img src="docs/images/document_original1.jpg" width="550" alt="Document original">

**Figure 1 — Document original avant traitement**

</div>

### 2. Résultat du prétraitement — OpenCV

L'image est convertie en niveaux de gris et son contraste est amélioré à l'aide de CLAHE.

<div align="center">

<img src="docs/images/preprocessing.jpg" width="650" alt="Image prétraitée">

**Figure 2 — Résultat du prétraitement avec OpenCV**

</div>

### 3. Résultat de la reconnaissance OCR — EasyOCR

EasyOCR détecte les zones textuelles et extrait le contenu présent dans le document.

<div align="center">

<img src="docs/images/ocr_result.jpg" width="750" alt="Résultat OCR">

**Figure 3 — Texte reconnu par EasyOCR**

</div>

### 4. Résultat de l'extraction IA — Llama 3.2

Le modèle analyse le texte reconnu et identifie les informations demandées.

<div align="center">

<img src="docs/images/llm_result.png" width="750" alt="Résultat LLM">

**Figure 4 — Extraction des informations par Llama 3.2**

</div>

### 5. Résultat final — Streamlit

Les informations extraites et validées sont présentées dans l'interface utilisateur.

<div align="center">

<img src="docs/images/interface.png" width="850" alt="Résultat final">

**Figure 5— Résultat final de l'extraction structurée**

</div>

### 6. Évaluation expérimentale — Comparaison des résultats

Afin d'évaluer le fonctionnement du système, une comparaison est réalisée entre les valeurs de référence (`ground_truth.json`) associées aux documents et les informations extraites automatiquement par le modèle **Llama 3.2** via **Ollama**.

Cette évaluation porte sur les cinq champs suivants :

- `nom`
- `prenom`
- `date`
- `numero_document`
- `organisme_emetteur`

Pour chaque champ, la valeur attendue est comparée à la valeur prédite par le modèle après normalisation (casse, accents et espaces). Le script attribue un statut à chaque comparaison :
- **✅ OK :** la valeur extraite correspond à la valeur attendue.
- **❌ FAUX :** une différence est détectée entre les deux valeurs.

Le programme calcule ensuite le nombre de champs correctement extraits par document ainsi que le taux global de correspondance sur l'ensemble des champs évalués.

<div align="center">

<img src="docs/images/testresult.png" width="900" alt="Comparaison des valeurs attendues et des prédictions de l'IA">

**Figure 6 — Résultats d'évaluation de l'extraction (12 / 25 champs corrects, soit 48.00 %) par comparaison entre les valeurs de référence et les prédictions de Llama 3.2 via Ollama.**

</div>

#### Analyse des résultats obtenus

Sur l'extrait évalué dans cette exécution (**25 champs** répartis sur les documents testés), le système obtient un score global de **12 / 25 champs corrects (48.00 %)** :

- **`clean_IDENTITY CARDS_FRENCH_IDCARD_ZJ_2025040700016.jpg`** : **2 / 5 (40.0 %)** — `nom` et `numero_document` sont exacts ; `prenom` manque les virgules, `date` utilise un tiret (`01.09-1972`) au lieu d'un point, et `organisme_emetteur` extrait l'autorité de délivrance avec une faute OCR (`PRÉFECIURE DE LA NIÈVRE ( 58 )`).
- **`clean_IDENTITY CARDS_FRENCH_IDCARD_ZJ_2025040700026.jpg`** : **2 / 5 (40.0 %)** — `nom` et `date` sont exacts ; `prenom` ne garde qu'un prénom (`SMAHANNE`), `numero_document` extrait la fin de la zone MRZ (`595232`), et `organisme_emetteur` subit une fragmentation OCR (`RÉ P U B L l Q U E FR A N Ç A`).
- **`clean_IDENTITY CARDS_FRENCH_IDCARD_ZJ_2025040700044.jpg`** : **3 / 5 (60.0 %)** — `nom`, `prenom` et `date` sont exacts ; `numero_document` ajoute un chiffre surnuméraire (`1106715005222`) et `organisme_emetteur` est déformé par l'OCR (`CARIE NATIONALE DIDENTIIEN`).
- **`clean_IDENTITY CARDS_FRENCH_IDCARD_ZJ_2025040700047.jpg`** : **4 / 5 (80.0 %)** — `nom`, `prenom`, `date` et `numero_document` sont exacts ; seul `organisme_emetteur` est prédit comme `Sécurité Sociale`.

**Observations clés :**
- Les champs d'identité directe (`nom`, `prenom`, `date`, `numero_document`) sont globalement bien reconnus, mais sensibles aux variations de formatage (séparateurs de date ou virgules) et aux confusions avec la bande MRZ.
- Le champ `organisme_emetteur` est le plus sensible aux erreurs OCR et aux ambiguïtés sémantiques entre l'en-tête du document et l'organisme de délivrance.

## 🧪 Protocole expérimental et évaluation

### 1. Objectif de l'évaluation

L'évaluation vise à examiner le fonctionnement du pipeline et à mesurer la qualité des informations extraites à partir des documents.

Elle porte principalement sur deux composants :

- La reconnaissance optique de caractères (OCR).
- L'extraction intelligente des informations par le modèle LLM.

### 2. Protocole de test

Chaque document est soumis aux étapes suivantes :

1. Chargement du document.
2. Prétraitement de l'image.
3. Extraction du texte avec EasyOCR.
4. Analyse du texte avec Llama 3.2.
5. Validation de la sortie avec Pydantic.
6. Comparaison des informations extraites avec les données de référence.

Les tests sont réalisés sur les documents disponibles dans le jeu de données.

### 3. Analyse des résultats

L'analyse des résultats permet d'identifier :

- La capacité d'EasyOCR à reconnaître correctement les informations présentes dans les documents.
- L'influence de la qualité des images sur la reconnaissance textuelle.
- La capacité de Llama 3.2 à identifier et structurer les informations.
- Les erreurs pouvant apparaître lors du passage du texte OCR vers le JSON final.

Les observations doivent être établies à partir des résultats expérimentaux obtenus.

---

## ⚠️ Limites du système

Malgré les fonctionnalités proposées, le système présente certaines limites :

- La qualité des résultats OCR dépend de la résolution et de la lisibilité des documents.
- Les images floues, inclinées ou mal éclairées peuvent entraîner des erreurs de reconnaissance.
- Les caractères arabes et les documents multilingues peuvent nécessiter un traitement OCR spécifique.
- Les erreurs produites par l'OCR peuvent influencer la qualité de l'extraction LLM.
- Le modèle de langage peut générer des informations incorrectes ou interpréter de manière erronée un texte ambigu.
- Le temps d'exécution dépend des ressources matérielles disponibles, notamment de la mémoire RAM et du processeur.

---

## 🚀 Perspectives d'amélioration

Plusieurs améliorations peuvent être envisagées :

- Ajouter des techniques avancées de correction et de normalisation des images.
- Améliorer la reconnaissance des documents multilingues, notamment arabes et français.
- Comparer plusieurs modèles de langage pour évaluer la qualité de l'extraction.
- Améliorer les prompts afin de réduire les erreurs de structuration.
- Ajouter un mécanisme de détection des champs manquants ou incertains.
- Mettre en place une évaluation quantitative plus approfondie sur un ensemble de documents annotés.
- Optimiser les performances du pipeline pour traiter plusieurs documents.

---

## 🔒 Confidentialité et sécurité

La confidentialité des documents constitue un aspect important du projet.

- Le modèle Llama 3.2 est exécuté localement à travers Ollama.
- Les documents sont traités sur la machine locale.
- Les données personnelles ne doivent pas être publiées sur GitHub.
- Les dossiers `data/` et `outputs/` sont exclus du dépôt à l'aide du fichier `.gitignore`.

> **Important :** les données utilisées pour les démonstrations publiques doivent être anonymisées ou fictives.

---

## 🛠️ Dépannage

<details>
<summary><b>Erreur de connexion à Ollama</b></summary>

Vérifier que l'application Ollama fonctionne et que le modèle Llama 3.2 est installé.

```bash
ollama list
```

</details>

<details>
<summary><b>OCR lent lors de la première exécution</b></summary>

EasyOCR peut télécharger ses modèles préentraînés lors du premier lancement. Le temps de traitement dépend également des ressources matérielles disponibles.

</details>

<details>
<summary><b>Erreur lors de la validation JSON</b></summary>

Vérifier que la réponse du modèle respecte le format JSON attendu et que les champs correspondent au schéma Pydantic.

</details>

<details>
<summary><b>Problème de reconnaissance du texte arabe</b></summary>

Vérifier les langues configurées dans EasyOCR et adapter le traitement aux documents multilingues.

</details>



---


## 👥 Répartition du travail & méthodologie de groupe

Le projet a été structuré selon une approche **itérative et modulaire** : nous avançons vers l'étape suivante uniquement après avoir testé et validé le bon fonctionnement de l'étape en cours.

- **Takwa Labidi** : rédaction du `README.md`, prétraitement des images (OpenCV / CLAHE), développement et visualisation du moteur OCR (EasyOCR), réalisation de l'interface `Streamlit`, préparation des données depuis `Kaggle` , tests et gestion du dépôt `GitHub`.

- **Hamza Mokrani** : compréhension et suivi du prétraitement des images et collaboration sur la validation des résultats OCR .

- **Yassine Zouaoui** : étude, compréhension, choix du modèle et suivi de l'extraction LLM `Ollama / Pydantic`.

---

## 👩‍💻 Mainteneuse du dépôt

**Takwa Labidi**, étudiante en troisième année de **Licence en Mathématiques et Informatique (L3)** à la **Faculté des Sciences de Tunis (FST)**, Université de Tunis El Manar.

🔗 **GitHub :** [@takwalabidi](https://github.com/takwalabidi)

🔗 **Projet :** [Smart Document Extractor](https://github.com/takwalabidi/smart-document-extractor)

---

<div align="center">

**Smart Document Extractor**



<div align="center">

Développé avec Python  🟦 OpenCV · 🟩 EasyOCR · 🟧 Ollama · 🟥 Streamlit

</div>
</div>



