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

* `import_xml.etree.py` : extrait les données des XML TEI/TXM au format TSV. Chaque ligne correspond à un mot.
* `import_xml.etree_txt.py` : produit un fichier TXT avec une ligne par tour de parole.
* `gliner_entrainement.py` : prépare les annotations et contient le code de la tentative de fine-tuning de GLiNER2.
* `Gliner_Présidio.py` : lit les TSV, reconstitue les tours, détecte les entités et applique les règles de pseudonymisation avec Presidio.
* `.gitignore` : exclut les données du corpus, les sorties et les fichiers temporaires.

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

* `doc` : nom du fichier XML source.
* `Date` : date de l'enregistrement, lorsqu'elle est disponible.
* `index_u` : identifiant du tour de parole.
* `who` : identifiant du locuteur.
* `code` : code associé à la personne qui parle.
* `start` et `end` : début et fin du tour de parole en timecode.
* `w_id` : identifiant du mot dans le XML.
* `lem` : lemme du mot.
* `POS` : catégorie morphosyntaxique du mot.
* `forme` : forme textuelle issue de `<txm:form>`.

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

* `*_NER.txt` : texte reconstitué et résultats bruts de GLiNER2.
* `*_annoté.txt` : transcription avec les entités détectées encadrées par des balises.
* `*modifié.tsv` : TSV d'origine avec la colonne `annoté`.
* `*_anonymise.txt` : texte après application des règles Presidio.

Les fichiers TXT annotés ne constituent pas une réexportation XML. Le script ne reconstruit pas l'arborescence TEI/TXM d'origine.

## État d'avancement et travaux restant à faire

Cette liste suit les principales étapes du développement. `[x]` indique une étape réalisée ou testée. `[ ]` indique un travail restant.

1. [x] Explorer la structure des XML TEI/TXM.
2. [x] Extraire les tours de parole et les mots.
3. [x] Produire une sortie TXT nettoyée.
4. [x] Exporter les données au format TSV.
5. [x] Ajouter les informations linguistiques et temporelles.
6. [x] Structurer les données avec pandas.
7. [x] Reconstituer les tours à partir des TSV.
8. [x] Définir les catégories d'entités pour GLiNER2.
9. [x] Détecter les entités avec le modèle pré-entraîné.
10. [x] Produire les résultats bruts et les textes annotés.
11. [x] Préparer les données pour le fine-tuning.
12. [x] Tester le fine-tuning. Le modèle obtenu est moins performant que le modèle de base.
13. [x] Intégrer Presidio aux résultats de GLiNER2.
14. [x] Mettre en place des règles initiales de pseudonymisation. Elles restent partielles.
15. [ ] Corriger les erreurs encore présentes dans les scripts.
16. [ ] Évaluer la détection avec la précision, le rappel et la F-mesure. Cette évaluation n'a pas été menée à terme.
17. [ ] Améliorer les annotations et la détection des entités.
18. [ ] Garantir la cohérence des pseudonymes entre les entretiens.
19. [ ] Prendre en compte les informations croisées entre plusieurs passages et documents.
20. [ ] Développer une méthode d'évaluation du risque de réidentification.
21. [ ] Ajouter une étape de relecture et de validation humaine.
22. [ ] Développer la ré-xmlisation des transcriptions.
23. [ ] Étudier l'utilisation de JSON comme format intermédiaire.
24. [ ] Reprendre le fine-tuning avec des annotations vérifiées et une évaluation fiable.

Le projet constitue un prototype. La détection et la pseudonymisation ne sont pas entièrement validées. Les résultats doivent être vérifiés avant toute diffusion.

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
