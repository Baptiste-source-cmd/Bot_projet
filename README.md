# Bot_projet
# Projet d'anonymisation du corpus CRIT

Ce projet présente le développement d'un prototype de préparation et de pseudonymisation de transcriptions d'entretiens. Les données sources sont des fichiers XML au format TEI/TXM.

Le travail a commencé par l'extraction des transcriptions. Les données ont ensuite été structurées en TXT et en TSV. GLiNER2 a été utilisé pour détecter les entités nommées. Une tentative de fine-tuning a suivi. Enfin, Presidio a été intégré pour appliquer des règles de pseudonymisation.

Plusieurs scripts fonctionnent, mais le prototype reste incomplet. Le fine-tuning n'a pas amélioré le modèle de base. Des erreurs persistent dans les scripts. L'évaluation de la détection n'a pas pu être menée à terme.

> Important : les traitements sont automatiques. Certaines informations identifiantes peuvent ne pas être détectées. D'autres éléments peuvent être annotés à tort. Les résultats doivent être relus avant toute utilisation ou diffusion. La pseudonymisation développée ne garantit pas, à elle seule, l'anonymat irréversible des personnes.

## Sommaire

* [Parcours de développement](#parcours-de-développement)
* [Contenu du dépôt](#contenu-du-dépôt)
* [Environnement et dépendances](#environnement-et-dépendances)
* [Formats de données](#formats-de-données)
* [1. Partir des fichiers XML TEI/TXM](#1-partir-des-fichiers-xml-teitxm)
* [2. Extraire et structurer les transcriptions](#2-extraire-et-structurer-les-transcriptions)
* [3. Préparer les données pour GLiNER2](#3-préparer-les-données-pour-gliner2)
* [4. Détecter et annoter les entités](#4-détecter-et-annoter-les-entités)
* [5. Expérimenter le fine-tuning](#5-expérimenter-le-fine-tuning)
* [6. Appliquer la pseudonymisation avec Presidio](#6-appliquer-la-pseudonymisation-avec-presidio)
* [Fichiers produits](#fichiers-produits)
* [État d'avancement et travaux restant à faire](#état-davancement-et-travaux-restant-à-faire)
* [Données et confidentialité](#données-et-confidentialité)
* [Documentation](#documentation)
* [Auteur](#auteur)

## Parcours de développement

Le projet s'est construit par étapes. Il a commencé par l'exploration des transcriptions XML TEI/TXM. Les données ont ensuite été extraites en TXT et en TSV, puis structurées avec pandas. GLiNER2 a servi à détecter les entités. Le fine-tuning a été testé, sans améliorer le modèle de base. Une première chaîne de pseudonymisation a ensuite été mise en place avec Presidio.

Les sections suivantes décrivent les scripts et les étapes du projet. La liste de suivi, avec les tâches réalisées ou tentées (`[x]`) et celles qui restent à faire (`[ ]`), figure à la fin du README.

## Contenu du dépôt

| Fichier | Fonction |
|---|---|
| `import_xml.etree.py` | Parcourt les XML TEI/TXM et extrait les données au format TSV. Chaque ligne correspond à un mot. |
| `import_xml.etree_txt.py` | Parcourt les XML TEI/TXM et produit un TXT avec une ligne par tour de parole. |
| `gliner_entrainement.py` | Prépare les données annotées et contient le code utilisé pour tenter le fine-tuning de GLiNER2. |
| `Gliner_Présidio.py` | Lit les TSV, reconstitue le texte des entretiens et détecte les entités avec GLiNER2. Le script produit des annotations et applique des règles de pseudonymisation avec Presidio. |
| `.gitignore` | Exclut notamment les données du corpus, les fichiers de sortie, les environnements virtuels et les fichiers temporaires. |

## Environnement et dépendances

Les scripts sont écrits en Python. Les principales bibliothèques utilisées sont :

* ElementTree (`xml.etree.ElementTree`), inclus dans Python, pour lire et parcourir les fichiers XML.
* pandas, pour lire et manipuler les fichiers TSV.
* GLiNER2, pour détecter les entités nommées et tester le fine-tuning.
* Presidio Anonymizer, pour appliquer les remplacements et les opérateurs personnalisés.

Installation des bibliothèques principales :

```bash
python -m pip install pandas gliner2 presidio-anonymizer
```

Pour l'installation locale de GLiNER2, le script mentionne aussi :

```bash
python -m pip install "gliner2[local]"
```

Le dépôt ne contient pas de fichier `requirements.txt`. Il ne précise pas non plus de version minimale de Python. Les versions des bibliothèques doivent donc être adaptées à l'environnement utilisé.

## Formats de données

Le corpus source contient des fichiers XML utilisant les espaces de noms TEI et TXM. Les scripts d'extraction s'appuient notamment sur les éléments suivants :

* `<u>` : un tour de parole.
* `<w>` : un mot.
* `<txm:form>` : la forme textuelle du mot.
* Les informations TXM associées au mot, comme le lemme et la catégorie morphosyntaxique.
* Les attributs du tour de parole, notamment `who`, `code`, `start` et `end`.

### Structure du TSV

Le script `import_xml.etree.py` crée un TSV avec les colonnes suivantes :

| Colonne | Contenu |
|---|---|
| `doc` | Nom du fichier XML source. |
| `Date` | Date de l'enregistrement, lorsqu'elle est disponible dans les attributs lus par le script. |
| `index_u` | Identifiant du tour de parole dans le document. |
| `who` | Identifiant du locuteur. |
| `code` | Code associé à la personne qui parle. |
| `start`, `end` | Début et fin du tour de parole, en timecode. |
| `w_id` | Identifiant du mot dans le XML. |
| `lem` | Lemme du mot. |
| `POS` | Catégorie morphosyntaxique du mot. |
| `forme` | Forme textuelle du mot, issue de `<txm:form>`. |

Une ligne du TSV correspond à un mot. Les mots d'un même tour peuvent être regroupés grâce à `index_u`.

### Structure du TXT

Le script `import_xml.etree_txt.py` produit une ligne par tour de parole. La structure est la suivante :

```text
who code start end : texte du tour de parole
```

Exemple :

```text
Témoin PIERRE 55.45000000 57.9999000000 : le corpus est dexmlisé
```

## 1. Partir des fichiers XML TEI/TXM

Les scripts d'extraction lisent les fichiers `.xml` présents dans le répertoire de travail courant (`os.getcwd()`). Ils écrivent aussi les fichiers produits dans ce répertoire.

Il faut donc lancer le script depuis le dossier contenant les XML. Une autre possibilité consiste à adapter le chemin dans le code.

Les deux scripts répondent à des besoins différents :

* `import_xml.etree.py` prépare une version TSV, avec une ligne par mot.
* `import_xml.etree_txt.py` prépare une version TXT, avec une ligne par tour de parole.

## 2. Extraire et structurer les transcriptions

### Export au format TSV

Lancer :

```bash
python import_xml.etree.py
```

Le script parcourt les éléments TEI `<u>`, puis les mots `<w>` qu'ils contiennent. Il récupère la forme textuelle, le lemme et la catégorie morphosyntaxique. Il récupère aussi les informations du tour de parole.

Le script produit un fichier `.tsv` portant le même nom que le XML source. Ce format est utilisé en entrée par `Gliner_Présidio.py`.

### Export au format TXT

Lancer :

```bash
python import_xml.etree_txt.py
```

Le script rassemble les mots de chaque tour de parole. Il produit un fichier `.txt` avec les informations du locuteur et les timecodes. Ce format peut servir de support à la préparation des annotations manuelles.

## 3. Préparer les données pour GLiNER2

Le script `gliner_entrainement.py` prépare un jeu de données à partir de fichiers `.txt`. Ces fichiers contiennent des entités annotées manuellement avec des balises. Exemple :

```xml
<u>Je suis allée à <ville>Montréal</ville> pour mes études.</u>
```

Le script suit plusieurs étapes :

1. Il parcourt les fichiers `.txt` du dossier défini par la variable `path`.
2. Il lit les balises d'annotation avec `XMLPullParser`.
3. Il construit des exemples `InputExample` avec le texte, les entités et leurs descriptions.
4. Il vérifie la validité et l'alignement des annotations.
5. Il sépare les exemples en trois ensembles : entraînement (80 %), validation (10 %) et test (10 %).
6. Il enregistre le jeu de test dans `test.jsonl`.
7. Il contient le code qui permet de lancer le fine-tuning de GLiNER2.

Les catégories utilisées sont `personne`, `organisation`, `ville`, `pays`, `lieu`, `origine`, `formation`, `métier`, `âge` et `date`.

Résultat de l'essai : le fine-tuning a été tenté, mais le modèle obtenu s'est révélé moins performant que le modèle de base `fastino/gliner2.5-multi-v1`. Il n'a donc pas apporté l'amélioration attendue. Aucune F-mesure (F1-score) exploitable n'a pu être calculée. Le protocole d'évaluation n'a pas été finalisé et le fine-tuning n'a pas donné de résultat satisfaisant.

Les principaux paramètres inscrits dans le script sont les suivants :

* Modèle de départ : `fastino/gliner2.5-multi-v1`.
* Répartition : 80 % entraînement, 10 % validation et 10 % test.
* Graine de séparation : `42`.
* Nombre d'époques : `3`.
* Taille de lot (`batch_size`) : `2`.

Les chemins sont à adapter. Le dossier d'annotations, le fichier `test.jsonl` et le dossier de sortie du modèle sont définis dans `gliner_entrainement.py`. Les chemins actuels sont des chemins Windows, comme `E:\CEM\CORPUS-CEM-TXM\...`. Ils doivent être modifiés selon l'environnement utilisé.

## 4. Détecter et annoter les entités

Le script `Gliner_Présidio.py` prend en entrée les fichiers `.tsv` issus de l'extraction XML.

### Préparation du texte

Le script suit plusieurs étapes :

1. Il lit le TSV avec pandas.
2. Il regroupe les formes (`forme`) par `index_u` pour reconstruire les tours de parole.
3. Il rassemble les tours en un texte de document. Les tours sont séparés par des retours à la ligne.
4. Il transmet ce texte à GLiNER2.

### Détection avec GLiNER2

Le modèle chargé par défaut est `fastino/gliner2.5-multi-v1`. Le script contient aussi une ligne commentée pour charger un modèle local fine-tuné. Cette option n'est pas activée par défaut.

GLiNER2 reçoit les catégories et leurs descriptions. Le script demande aussi les scores de confiance et les positions des entités (`include_confidence=True` et `include_spans=True`). Ces positions servent à produire les annotations. Elles sont également transmises à Presidio.

### Fichiers d'annotation

Le script produit un fichier contenant les résultats bruts de GLiNER2. Il produit aussi un fichier dans lequel les entités détectées sont entourées de balises portant le nom de leur catégorie.

L'annotation est automatique. Elle n'a pas fait l'objet d'une validation exhaustive. Elle peut donc contenir des oublis et des erreurs de catégorisation.

## 5. Expérimenter le fine-tuning

Le fine-tuning est une expérimentation. Il n'a pas permis d'obtenir une amélioration. Le modèle obtenu était moins performant que le modèle pré-entraîné de départ. Le script principal utilise donc le modèle de base.

L'évaluation quantitative reste incomplète. La F-mesure n'a pas été calculée dans un protocole fiable. Il n'a donc pas été possible de comparer correctement le modèle de base et le modèle fine-tuné.

Il reste à revoir la qualité et la quantité des annotations. Il faut aussi revoir la constitution du jeu de test et la méthode d'évaluation avant de reprendre cette expérimentation.

## 6. Appliquer la pseudonymisation avec Presidio

Dans `Gliner_Présidio.py`, GLiNER2 détecte les entités. Presidio ne réalise pas une deuxième détection. Il reçoit les catégories et les positions fournies par GLiNER2 via des objets `RecognizerResult`. Il applique ensuite les opérateurs définis dans le dictionnaire `operators_config`.

Le script combine plusieurs traitements :

* Un opérateur personnalisé applique une fonction de pseudonymisation à certaines catégories.
* L'opérateur `keep` conserve certaines catégories.
* L'opérateur `replace` remplace d'autres catégories par des marqueurs, par exemple `<DATE>` ou `<ORGANISATION>`.

Ces règles constituent une première implémentation. Elles ne forment pas encore une politique de pseudonymisation complète. Elles doivent être vérifiées sur les transcriptions. Elles doivent aussi être adaptées aux catégories, aux exceptions et aux exigences du corpus.

Le script traite les entités détectées dans le texte fourni. Il ne recoupe pas automatiquement plusieurs entretiens. Il ne réalise pas non plus d'analyse globale du risque de réidentification. Enfin, il ne garantit pas qu'une même personne ou une même institution reçoive un traitement cohérent dans tous les fichiers. Ces contrôles restent à concevoir.

## Fichiers produits

Pour chaque TSV traité, `Gliner_Présidio.py` crée un sous-dossier dans `résultats/`. Ce dossier porte le nom du fichier source. Le script écrit actuellement les sorties suivantes :

| Fichier de sortie | Contenu |
|---|---|
| `*_NER.txt` | Texte reconstitué et résultats bruts retournés par GLiNER2. |
| `*_annoté.txt` | Transcription avec les entités détectées encadrées par des balises. |
| `*modifié.tsv` | TSV d'origine enrichi avec la colonne `annoté`. |
| `*_anonymise.txt` | Texte après application des règles Presidio. |

Les fichiers TXT annotés ne constituent pas une réexportation XML. Le script ne reconstruit pas l'arborescence TEI/TXM d'origine.

## État d'avancement et travaux restant à faire

Cette liste reprend les étapes du projet dans leur ordre de réalisation. Les cases cochées correspondent à des tâches réalisées ou tentées. Les cases non cochées indiquent les travaux qui restent à faire ou les fonctionnalités qui n'ont pas été développées.

1. [x] Explorer les fichiers XML TEI/TXM pour identifier les balises des tours de parole, des mots et des locuteurs.
2. [x] Extraire les tours de parole et les mots à partir des balises XML pertinentes.
3. [x] Créer une première sortie TXT. Retirer les balises XML non nécessaires et conserver le texte, les informations sur les locuteurs et les timecodes.
4. [x] Adapter l'extraction pour produire des fichiers TSV. Chaque ligne correspond à un mot. Les colonnes conservent les informations linguistiques et contextuelles.
5. [x] Ajouter les informations disponibles dans les XML, notamment les dates, les lemmes et les catégories morphosyntaxiques.
6. [x] Structurer et manipuler les données avec pandas.
7. [x] Reconstituer les tours de parole à partir des TSV en regroupant les mots selon leur identifiant (`index_u`).
8. [x] Définir les catégories d'entités à rechercher et rédiger des descriptions pour GLiNER2.
9. [x] Appliquer le modèle pré-entraîné GLiNER2 aux transcriptions. Récupérer les entités, leurs catégories, leurs positions et leurs scores de confiance.
10. [x] Produire les sorties de détection : résultats bruts, texte annoté et TSV complété par une colonne d'annotation.
11. [x] Préparer des données annotées manuellement et développer un script de préparation du jeu de données pour le fine-tuning.
12. [x] Tenter le fine-tuning de GLiNER2 à partir de ces annotations. Le modèle obtenu s'est révélé moins performant que le modèle de base. L'entraînement a été tenté, mais il n'a pas apporté l'amélioration attendue.
13. [x] Intégrer Presidio à la chaîne de traitement. Lui transmettre les entités et les positions détectées par GLiNER2, sans effectuer une seconde détection.
14. [x] Mettre en place une première série de règles de pseudonymisation. Des opérateurs personnalisés sont utilisés pour certaines catégories. D'autres catégories sont remplacées par des marqueurs. Ces règles restent partielles.
15. [ ] Corriger les erreurs persistantes dans les scripts. Elles concernent notamment la détection, la catégorisation, les positions et la production des fichiers.
16. [ ] Valider la détection sur un jeu de référence fiable. Calculer la précision, le rappel et la F-mesure (F1-score). Cette évaluation n'a pas été menée à terme. Le fine-tuning n'a pas produit de modèle satisfaisant et le protocole d'évaluation n'a pas été finalisé.
17. [ ] Améliorer les annotations et la détection pour réduire les entités oubliées, les erreurs de catégorie et les faux positifs.
18. [ ] Stabiliser la pseudonymisation et vérifier que les règles sont appliquées à toutes les entités concernées.
19. [ ] Assurer la cohérence des pseudonymes dans tout le corpus. Une même personne, un même lieu ou une même institution doit recevoir un traitement cohérent dans les différents entretiens.
20. [ ] Prendre en compte les recoupements entre plusieurs passages et plusieurs entretiens. Examiner aussi les sources externes lorsque cela est pertinent. Cette étape n'a pas été développée.
21. [ ] Mettre en place une méthode de gestion du risque de réidentification. Examiner notamment les risques d'isolement, de liaison et d'inférence. Le prototype ne réalise pas cette analyse automatiquement.
22. [ ] Développer une procédure de relecture et de validation humaine. Elle devra être adaptée au niveau de risque des transcriptions. Elle devra aussi aider à décider si certains détails doivent être généralisés ou retirés.
23. [ ] Développer le mécanisme inverse de ré-xmlisation pour réintégrer les transcriptions traitées dans une structure TEI/TXM valide. Cette fonctionnalité n'a pas été programmée.
24. [ ] Étudier l'utilisation de JSON comme format intermédiaire pour représenter les transcriptions, les tours de parole et les entités. Cette piste a été envisagée, mais aucune conversion ni aucun traitement JSON n'ont été développés.
25. [ ] Reprendre éventuellement le fine-tuning avec des annotations plus fiables. Définir un protocole expérimental mieux contrôlé et une évaluation indépendante du modèle de base.

Les étapes cochées correspondent à des développements réalisés ou à des essais effectivement menés. Les étapes non cochées correspondent à des améliorations envisagées, à des validations non effectuées ou à des fonctionnalités qui n'ont pas été développées. Le projet reste un prototype de chaîne de traitement. Il ne constitue pas un système d'anonymisation entièrement validé.

## Données et confidentialité

Les données du corpus ne sont pas incluses dans le dépôt. Elles présentent un caractère confidentiel et sont stockées séparément. Le fichier `.gitignore` exclut notamment les extensions suivantes :

* `.xml`
* `.tsv`
* `.txt`

Il faut vérifier le contenu du dépôt avant chaque commit. Aucun fichier contenant des données confidentielles ne doit être publié.

## Documentation

* [Documentation Python : ElementTree](https://docs.python.org/3/library/xml.etree.elementtree.html)
* [Documentation Python : `unicodedata`](https://docs.python.org/3/library/unicodedata.html)
* [Documentation pandas : `read_csv`](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html)
* [GLiNER](https://github.com/urchade/GLiNER)
* [GLiNER2](https://github.com/fastino-ai/GLiNER2)
* [Presidio : documentation](https://presidio.dataprivacystack.org/)
* [Presidio : API Python de l'anonymiseur](https://presidio.dataprivacystack.org/api/anonymizer_python/)

## Auteur

Développé dans le cadre d'un projet universitaire d'anonymisation de données, avec la collaboration de collègues.
