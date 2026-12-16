# Practical Work 3 - Databricks : Report

Group Members: Romain Mariotti, Arlind Baftiju

## Submission steps

1. Insert the group members names just bellow the title.
2. Export the Notebook files from Databricks in `HTML` format once completed with the cell outputs.
3. Place them in the folder `export`.
4. Correct if needed the links in the section [Exported Notebooks](#exported-notebooks).
5. Answer to the questions in the section [Questions](#questions).

## Exported Notebooks

1. [Exercise 1 - National Statistics](/export/exercise1.html)
2. [Exercise 2 - ECG automatic model training and evaluation](/export/exercise2.html)
3. [Exercise 3 - Image compressing with KMeans](export/exercise3.html)

## Questions

### Exercise 1 - National Statistics

#### Exercise 1.2.1

- A:
  - Describe one problem that would arise if this anomaly were not fixed.
- B:
  - In case of a casting error, what are your options (drop the row, set the value to NULL, move the row to a quarantine table, or correct the value), and what does each cost you?
- C:
  - Look at the columns `PROVIDER`, `PATIENT`, `PAYER_COVERAGE` and `REASONCODE`. For each one, answer: if this value is missing (`NULL`), can the row still be used for the workload analysis?
  - Is a `NULL` value always a "missing value"? Give an example where it would not be the case.
  - One way to handle `NULL` values is to replace them with "Sentinel" values (0, -1, 9999), explain the limit of this system and how it could break mathematical calculations. Describe a better way to handle this case.

_TODO_

#### Exercise 1.2.2

- Explain the limitations of the threshold choice, and of computing the total distance as the simple sum of the three distances.
- Levenshtein counts the edits between two spellings, but names are more than strings. When a patient gives their name orally at registration, staff may write it down as they hear it. For example, the same patient could be recorded as “Caitlin” in one state and “Katelyn” in another, or as “Wright” and “Rite”. They sound alike but the spelling differs a lot and Levenshtein would fail. Describe, without implementing it, an approach that could handle this issue.
- The exercise assumes duplicates only come in pairs. Now suppose a patient was seen in three states, A, B and C, and so has three records. Without implementing it, picture the the problem as a graph.
  - What are the nodes and edges?
  - What does the list of matched pairs represent?
  - How could this graph be used to assign one identifier per patient?

_TODO_

#### Exercise 1.2.3

- Explain the difference between direct identifiers, quasi-identifiers and sensitive attributes.
- Why is it not enough to simply to simply delete the columns containing the patients name? Read about and explain the concept of k-anonymity and give a combination of non-name columns that could single out a patient.

_TODO_

#### Exercise 1.4

##### Exercise 1.4 - Q1

- Add a screenshot of the scatter plot below.

- Answer the following questions:
  - Which 3 cities are clearly understaffed?

_TODO_

##### Exercise 1.4 - Q2

- Add a screenshot of the heat map below.

- Answer the following questions:
  - Darker cells show where the demand comes from. Comparing rows shows whether the same age groups dominate in every state. Which 2 age bands account for the most care hours? Give their values.
  - Is the pattern the same in every state? Discuss any outliers.

_TODO_

##### Exercise 1.4 - Q3

- Add a screenshot of the bar chart below.

- Answer the following question:
  - Administrative work accounts for most care hours in every state. Is that realistic? Look at a few DESCRIPTION values classified as Administrative, and explain why ai_classify may have assigned them to this category.

_TODO_

### Exercise 2 - ECG automatic model training and evaluation

#### 2.14 : Screenshots of Job + proof running successfully

Pour automatiser la pipeline complète, nous avons d'abord réinitialisé les volumes et les tables Delta puis commenté la cellule de création SQL afin qu'elle ne relance pas de suppression à chaque exécution. Nous avons ensuite créé le Job `Job_ex2` en mode Serverless pointant sur notre notebook, avec un trigger **File arrival** branché sur `/Volumes/labo_datamngt/default/ex_ecg/` et un délai d'attente d'une minute après la dernière modification (`Wait after last change = 00h 01m`) pour laisser le temps à l'upload complet de chaque lot de fichiers.

![Configuration du Job ex2](img/ex2_job_1.png)

![Configuration du trigger File arrival](img/ex2_job_2.png)

Nous avons d'abord déposé la première partie des enregistrements (`1**`) dans le volume `ex_ecg`, attendu la fin du premier run, puis ajouté le reste du dataset (`2**`). Comme on le voit dans l'historique ci dessous, les deux exécutions se sont bien lancées automatiquement (`By file arrival`) et se sont terminées avec le statut **Succeeded** (3m 4s pour le premier run puis 3m 44s pour le second, ce qui est logique puisque le deuxième lot traite davantage de données dans la couche silver et lors de l'entraînement).

![Preuve d'exécution réussie des deux runs](img/ex2_job_runs.png)

#### 2.15 : SQL Command + Screenshots dashboard

Pour alimenter les graphiques de validation du dashboard, nous avons créé un dataset SQL sur la table `labo_datamngt.default.ex_ecg_val_metrics`. La requête calcule pour chaque `run_id` la moyenne et l'écart type des 5 métriques sur les 5 folds, ainsi que les bornes basse et haute (`mean - std` et `mean + std`) utilisées pour afficher les bandes d'erreur. La table `labo_datamngt.default.ex_ecg_test_metrics` a été ajoutée directement comme second dataset sans requête SQL.

```sql
SELECT
    run_id,
    MIN(run_timestamp) AS run_timestamp,
    COUNT(*) AS n_folds,

    AVG(accuracy) AS accuracy_mean,
    STDDEV(accuracy) AS accuracy_std,
    -- bornes basse et haute pour les barre derreur du dashboard
    AVG(accuracy) - STDDEV(accuracy) AS accuracy_low,
    AVG(accuracy) + STDDEV(accuracy) AS accuracy_high,

    AVG(precision) AS precision_mean,
    STDDEV(precision) AS precision_std,
    AVG(precision) - STDDEV(precision) AS precision_low,
    AVG(precision) + STDDEV(precision) AS precision_high,

    AVG(recall) AS recall_mean,
    STDDEV(recall) AS recall_std,
    AVG(recall) - STDDEV(recall) AS recall_low,
    AVG(recall) + STDDEV(recall) AS recall_high,

    AVG(f1) AS f1_mean,
    STDDEV(f1) AS f1_std,
    AVG(f1) - STDDEV(f1) AS f1_low,
    AVG(f1) + STDDEV(f1) AS f1_high,

    AVG(roc_auc) AS roc_auc_mean,
    STDDEV(roc_auc) AS roc_auc_std,
    AVG(roc_auc) - STDDEV(roc_auc) AS roc_auc_low,
    AVG(roc_auc) + STDDEV(roc_auc) AS roc_auc_high
FROM labo_datamngt.default.ex_ecg_val_metrics
GROUP BY run_id
ORDER BY run_timestamp
```

![Dashboard final ECG Model Evaluation](img/ex2_full_dashboard.png)

Sur le dashboard final, on compare facilement les deux runs automatiques (`20261216_144010` après la partie 1 et `20261216_144652` après l'ajout de la partie 2) :

* En validation croisée (5 premiers graphiques), l'ajout des patients de la partie 2 fait légèrement progresser la moyenne d'accuracy (environ 0,55 à 0,59), de précision (environ 0,35 à 0,44) et de F1 (environ 0,36 à 0,47), tandis que le ROC AUC reste stable autour de 0,63 et que le recall baisse un peu (environ 0,63 à 0,54). Le point le plus interessant est que **les bandes d'erreur se resserrent sur toutes les métriques**, ce qui montre que notre modèle devient plus stable d'un fold à l'autre avec davantage de patients.
* Sur le jeu de test (dernier graphique), toutes les courbes montent nettement au deuxième run : le **ROC AUC passe d'environ 0,31 à 0,65**, l'accuracy de 0,40 à 0,64, la précision de 0,13 à 0,49, le F1 de 0,12 à 0,39 et le recall de 0,12 à 0,32. Comme les 9 patients de test sont fixes entre les deux exécutions, disposer d'un ensemble d'entraînement beaucoup plus varié au second run permet clairement au classifieur de mieux généraliser sur des patients jamais vu.

### Exercise 3 - Image compressing with KMeans

#### 3.10 : Screenshot of Job + proof running successfully

_TODO_

### Exercise 4 - Extra questions

#### 4.1 Using the `factinternetsales` and `dimdate` tables shown in the relational schema bellow, write an SQL query that returns, for each customer, the delivery date and the cumulative sum of `TotalProductCost` up to and including that date.

<ul style='font-weight:bold'> 
    <li>The running total must restart for each customer.</li>
    <li>The delivery dates must be processed in chronological order.</li>
    <li>Use a window function with <code>PARTITION BY</code>.</li>
    <li>Name the cumulative column <code>sum_cumulative</code>.</li>
</ul>

<img src="img/ex4_1.png" alt="schema_relationnel_4_1" style="width: 70%; height: auto; display: block; margin-left: auto; margin-right: auto;">

```sql
-- TODO ADD HERE SQL COMMAND
```

#### 4.2 Databricks dashboards make it possible to publish visualizations into the web. Give the main advantage of performing a visualization on the Web compared to a document (printed report for example). Then describe at least two examples of this advantage.

_TODO_

#### 4.3 Explain what the Shannon communication model (1948) has indirectly brought to the field of data visualization.

_TODO_

#### 4.4 A scale has been applied to the time series data of the first diagram in the figure bellow, resulting in the display of the second diagram. Explain what this scale is and describe what information it gives compared to the first diagram.

<img src="img/ex4_4.png" alt="schema_relationnel_4_4" style="width: 70%; height: auto; display: block; margin-left: auto; margin-right: auto;">

_TODO_
