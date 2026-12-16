# Practical Work 4 - Databricks : Report

Group Members: Romain Mariotti, Arlind Baftiju

## Submission steps

1. Insert the group members names just bellow the title.
2. Export the Notebook files from Databricks in `HTML` format once completed with the cell outputs.
3. Place them in the folder `export`.
4. Correct if needed the links in the section [Exported Notebooks](#exported-notebooks).
5. Answer to the questions in the section [Questions](#questions).

## Exported Notebooks

1. [Exercise 1 - National Statistics](export/exercise1.html)
2. [Exercise 2 - ECG automatic model training and evaluation](export/exercise2.html)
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

**A. Harmonisation des dates de fin.** Les sources utilisent deux noms pour la même information : `END` et `STOP`. Sans correction, une analyse utilisant uniquement `STOP` ignorerait notamment les dates de fin des 1 200 rencontres de la source CA. Les durées deviendraient `NULL` et les sommes sous-estimeraient la charge. Nous créons `STOP_END = coalesce(STOP, END)`, puis supprimons les deux anciennes colonnes. Les contrôles ne trouvent ensuite aucune date nécessaire manquante ni durée négative.

**B. Erreurs de conversion.** Les quatre possibilités ont des coûts différents :

| Traitement | Avantage | Coût ou risque |
|---|---|---|
| Supprimer la ligne | Table directement exploitable | Perte de la rencontre entière et de ses heures ; biais possible si les erreurs ne sont pas aléatoires. |
| Remplacer seulement la valeur par `NULL` | Préserve la rencontre pour les analyses indépendantes du montant | Le montant reste inconnu ; il faut le signaler et surveiller la proportion de valeurs absentes. |
| Mettre la ligne en quarantaine | Conserve la donnée brute pour diagnostic et retraitement | Stockage, suivi et procédure de réintégration ; les agrégats courants restent incomplets tant que la ligne est exclue. |
| Corriger la valeur | Peut conserver toute l'information utile | Demande une règle vérifiable ou un retour à la source ; une correction supposée peut fabriquer une information fausse. |

Conformément à l'exercice, nous utilisons `try_cast`, filtrons les **7 valeurs invalides** et convertissons `PAYER_COVERAGE` en `DECIMAL(18,2)`. La table passe de **9 677 à 9 670 rencontres**. Ce filtrage est imposé ici ; pour une étude de charge réelle, un montant inconnu n'obligerait pas à supprimer une rencontre dont le provider et les dates sont valides.

**C. Utilité d'une ligne contenant `NULL`.**

| Colonne absente | Utilisation possible pour la charge |
|---|---|
| `PROVIDER` | La rencontre peut contribuer à un total global si ses dates sont valides, mais elle ne peut pas être affectée de façon fiable à un professionnel, une ville ou un État via la table providers. |
| `PATIENT` | La charge du provider et les heures restent calculables ; la tranche d'âge et l'identité du patient ne peuvent pas être attribuées. On conserve une catégorie d'âge inconnu. |
| `PAYER_COVERAGE` | Oui pour les rencontres et leurs durées ; seul le montant pris en charge est indisponible. |
| `REASONCODE` | Oui : la charge et la durée ne dépendent pas de ce code. Une analyse clinique détaillée du motif reste limitée. |

`NULL` ne signifie pas toujours une saisie oubliée : `DEATHDATE = NULL` peut représenter un patient encore vivant, et un motif clinique peut être non applicable lors d'un contrôle de routine. Il faut connaître la sémantique de la source avant d'interpréter ces cas.

Les sentinelles numériques sont ambiguës et participent aux calculs : remplacer un montant inconnu par 0 fait baisser la moyenne, et 9999 l'augmente artificiellement ; -1 peut produire des valeurs impossibles. Nous conservons donc les **4 196 `REASONCODE` nuls** après filtrage, sans inventer de code, et remplaçons uniquement les descriptions absentes par « Aucun motif enregistré ». Ce libellé ne prétend pas que le patient n'avait aucun problème. Une meilleure approche générale consiste à garder `NULL`, ajouter si nécessaire un indicateur expliquant son origine, et publier les effectifs connus/inconnus avec les agrégats.

#### Exercise 1.2.2

- Explain the limitations of the threshold choice, and of computing the total distance as the simple sum of the three distances.
- Levenshtein counts the edits between two spellings, but names are more than strings. When a patient gives their name orally at registration, staff may write it down as they hear it. For example, the same patient could be recorded as “Caitlin” in one state and “Katelyn” in another, or as “Wright” and “Rite”. They sound alike but the spelling differs a lot and Levenshtein would fail. Describe, without implementing it, an approach that could handle this issue.
- The exercise assumes duplicates only come in pairs. Now suppose a patient was seen in three states, A, B and C, and so has three records. Without implementing it, picture the the problem as a graph.
  - What are the nodes and edges?
  - What does the list of matched pairs represent?
  - How could this graph be used to assign one identifier per patient?

**Seuil et somme des distances.** Un seuil de 3 est un compromis : trop élevé, il fusionne des personnes différentes ayant des noms proches ; trop faible, il manque les variantes d'un même patient. Trois modifications sont importantes pour un nom très court, mais faibles pour un nom long. La somme donne le même poids à `FIRST`, `MIDDLE` et `LAST`, sans tenir compte de leur longueur, de la fréquence des noms, des initiales ni de l'absence fréquente d'un deuxième prénom. Elle traite aussi mal les changements de nom ou les inversions de champs. Un nom proche est un indice, pas une preuve d'identité. En pratique, il faudrait valider le seuil sur des paires annotées et combiner plusieurs critères autorisés.

**Variantes phonétiques.** Une approche consiste à normaliser les noms, puis à comparer des codes de prononciation, par exemple avec **Double Metaphone**, en complément de la distance orthographique. Deux écritures différentes mais de sonorité proche deviennent ainsi des candidats au rapprochement. Il faudrait ensuite confirmer ces candidats avec d'autres attributs disponibles et autorisés, et réviser les cas ambigus : les homophones peuvent aussi désigner des personnes différentes, et les règles phonétiques dépendent de la langue. [Référence : NIST, Double Metaphone](https://xlinux.nist.gov/dads/HTML/doubleMetaphone.html).

**Extension à un graphe.** Chaque fiche patient est un nœud ; une arête relie deux fiches jugées correspondantes. La liste des paires détectées est donc la liste des arêtes, pas directement la liste des patients. Avec A-B et B-C, les trois fiches appartiennent à la même composante connexe, même sans arête A-C. On peut calculer les composantes connexes et affecter à chacune un identifiant commun, par exemple le plus petit `Id`. Cette fermeture transitive exige des contrôles : une seule fausse arête peut fusionner deux groupes de personnes.

**Résultat du labo.** Le seuil demandé détecte **3 paires disjointes**. Le contrôle du degré des nœuds confirme que chaque identifiant rapproché appartient à une seule paire. Le `MASTER_ID` est le plus petit identifiant de chaque paire ; les autres conservent leur `Id`. Les **175 lignes** sont conservées, afin de garder les correspondances avec les identifiants sources des rencontres. Nous avons également détecté **2 identifiants sources réutilisés sur plusieurs fiches** : cette collision est distincte des trois paires et n'est pas résolue en choisissant arbitrairement une personne.

#### Exercise 1.2.3

- Explain the difference between direct identifiers, quasi-identifiers and sensitive attributes.
- Why is it not enough to simply to simply delete the columns containing the patients name? Read about and explain the concept of k-anonymity and give a combination of non-name columns that could single out a patient.

**Types d'attributs.** Un identifiant direct permet d'identifier une personne, comme son nom complet, son SSN ou un numéro d'identification professionnel. Un quasi-identifiant semble moins révélateur isolément, mais peut identifier une personne par combinaison ou par rapprochement externe : date de naissance, sexe, code postal, ville. Un attribut sensible décrit une information à protéger, comme un diagnostic, un motif de consultation ou des informations financières. Ces rôles peuvent se recouper selon le contexte.

**Pourquoi supprimer les noms ne suffit pas.** Une combinaison telle que **date de naissance exacte + sexe + code postal** peut ne correspondre qu'à une seule personne et permettre de retrouver son dossier à l'aide d'une autre source. La **k-anonymité** exige que chaque combinaison des quasi-identifiants retenus soit partagée par au moins *k* personnes dans les données publiées. On peut généraliser les valeurs, par exemple utiliser une tranche d'âge, ou supprimer certaines informations pour atteindre cette propriété. Elle ne garantit pas à elle seule la confidentialité des attributs sensibles, notamment si tous les membres d'un groupe ont le même diagnostic. [Référence : L. Sweeney, k-anonymity: a model for protecting privacy, 2002](https://dataprivacylab.org/dataprivacy/projects/kanonymity/kanonymity.pdf).

**Application.** Nous conservons `Id`, `ORGANIZATION`, `SPECIALITY`, `CITY` et `STATE` pour les providers, et uniquement `Id`, `MASTER_ID` et `age_band` pour les patients. Les noms, coordonnées précises, numéros personnels/professionnels et autres attributs non nécessaires sont retirés des tables Silver correspondantes. Les dates exactes servent au calcul de l'âge puis sont supprimées. Les vivants sont évalués au **16 décembre 2026**, date fixée pour la reproductibilité ; les personnes décédées à leur date de décès. `age_band` contient la borne inférieure d'une tranche de dix ans.

Il s'agit d'une **minimisation et d'une pseudonymisation**, pas d'une démonstration de k-anonymité : les clés techniques et les petites combinaisons ville/spécialité restent potentiellement identifiantes. Les tables Bronze conservent les données sources. Leur accès doit donc être limité dans une mise en production, tout comme l'accès aux anciennes versions Delta.

#### Exercise 1.4

##### Exercise 1.4 - Q1

- Add a screenshot of the scatter plot below.

- Answer the following questions:
  - Which 3 cities are clearly understaffed?

![Nuage de points du dashboard Exercise1 : rencontres et providers par ville](img/ex1_q1_dashboard.png)

Parmi les 30 villes retenues par le nombre de rencontres, les trois plus fortes charges **en rencontres par provider** sont :

| Ville | Rencontres | Providers distincts | Rencontres/provider | Heures cumulées |
|---|---:|---:|---:|---:|
| CITY OF COMMERCE (CA) | 436 | 1 | 436,00 | 1 830,95 |
| PUYALLUP (WA) | 787 | 4 | 196,75 | 2 969,47 |
| WATSONVILLE (CA) | 171 | 1 | 171,00 | 259,91 |

Ces villes combinent beaucoup de rencontres avec peu de providers, ce qui les signale comme prioritaires pour examiner un éventuel sous-effectif. Le ratio explicite notre critère de sélection ; le seul total de rencontres favoriserait aussi des villes disposant de davantage de professionnels. Ce graphique ne démontre toutefois pas une pénurie : l'extrait ne donne ni les équivalents temps plein, ni la capacité disponible, ni une charge comparable par spécialité. Les heures correspondent aux durées des rencontres, pas nécessairement au temps de travail actif de chaque provider.

##### Exercise 1.4 - Q2

- Add a screenshot of the heat map below.

- Answer the following questions:
  - Darker cells show where the demand comes from. Comparing rows shows whether the same age groups dominate in every state. Which 2 age bands account for the most care hours? Give their values.
  - Is the pattern the same in every state? Discuss any outliers.

![Heatmap du dashboard Exercise1 : rencontres par État et tranche d'âge](img/ex1_q2_dashboard.png)

**Les deux tranches qui cumulent le plus d'heures**, tous États confondus, sont les **50-59 ans : 10 890,12 h**, puis les **70-79 ans : 8 927,59 h**. Nous les obtenons en sommant `total_care_hours` sur les États et les catégories. La couleur de la heatmap représente le **nombre de rencontres**, conformément à l'énoncé : elle ne permet pas de déduire directement le classement des heures.

Le profil n'est pas identique dans tous les États :

| État | Tranche avec le plus de rencontres | Tranche connue avec le plus d'heures |
|---|---|---|
| CA | 70-79 ans : 852 rencontres | 50-59 ans : 8 077,70 h |
| IA | 50-59 ans : 229 rencontres | 40-49 ans : 2 239,69 h |
| TX | 0-9 ans : 627 rencontres | 70-79 ans : 5 626,25 h |
| WA | 60-69 ans : 910 rencontres | 60-69 ans : 3 641,16 h |

Les 0-9 ans au Texas et les 60-69 ans à Washington ressortent particulièrement dans les effectifs. En Californie, les 50-59 ans concentrent beaucoup d'heures sans être la tranche la plus fréquente : des rencontres plus longues peuvent expliquer cet écart. Ces volumes bruts ne sont pas des taux par habitant ou par patient.

**Limite de qualité en Iowa :** l'âge est inconnu pour **188 rencontres**, soit **2 284,16 h**, davantage que chacune des tranches connues de cet État. Parmi elles, 116 référencent un patient absent et 72 un identifiant patient ambigu. Nous conservons ces soins sous « Inconnu » ; les exclure ferait baisser artificiellement la charge. Cette incertitude limite la comparaison des profils d'âge de l'Iowa. Les tranches correspondent à l'âge à la date de référence définie en 1.2.3, pas à l'âge au moment de chaque rencontre.

##### Exercise 1.4 - Q3

- Add a screenshot of the bar chart below.

- Answer the following question:
  - Administrative work accounts for most care hours in every state. Is that realistic? Look at a few DESCRIPTION values classified as Administrative, and explain why ai_classify may have assigned them to this category.

![Barres empilées du dashboard Exercise1 : heures par État et catégorie](img/ex1_q3_dashboard.png)

La catégorie `Administrative` domine effectivement les heures dans les quatre États :

| État | Heures classées Administrative | Heures totales | Part Administrative |
|---|---:|---:|---:|
| CA | 12 305,80 | 14 962,36 | 82,2 % |
| IA | 7 102,46 | 9 424,06 | 75,4 % |
| TX | 11 852,72 | 17 962,69 | 66,0 % |
| WA | 6 031,17 | 8 639,77 | 69,8 % |

**Ce résultat ne prouve pas que la majorité du travail réel est administratif.** Parmi les descriptions classées ainsi, nous trouvons notamment `Death Certification`, `Preoperative coordination (regime/therapy)`, `Hospital admission (procedure)`, `Admission to surgical department (procedure)`, `Follow-up consultation (procedure)` et `Telemedicine consultation with patient (procedure)`.

La certification et la coordination évoquent effectivement des démarches administratives. En revanche, une admission, une consultation de suivi ou une téléconsultation peut comprendre des soins importants. `ai_classify` ne reçoit ici qu'un intitulé court, souvent générique, et doit choisir parmi cinq catégories. Les mots « admission », « coordination » ou « encounter », ainsi que l'absence de catégorie générale « consultation/soin », peuvent favoriser `Administrative` lorsqu'aucun terme n'indique clairement une urgence, une blessure, une maladie chronique ou de la prévention. Le modèle ne dispose pas du détail des actes ni d'une mesure du temps administratif.

De plus, la durée `STOP_END - START` peut englober un séjour entier : classer son intitulé comme administratif affecte **toute cette durée** à cette catégorie. Elle n'est donc pas équivalente au temps passé à remplir des formulaires. Il faudrait valider un échantillon avec un expert, préciser les catégories et distinguer les tâches et leurs durées avant d'interpréter ces barres comme une mesure réelle de charge administrative.

**Contrôle de cohérence final.** Les deux tables Gold totalisent chacune **9 670 rencontres** et environ **50 988,89 h**, conformément à Silver. Les agrégats sont uniques sur leurs clés ; les jointures ne perdent ni ne multiplient les rencontres. Les catégories ont été calculées sur les descriptions distinctes puis matérialisées afin de réutiliser le même résultat lors des relances.

### Exercise 2 - ECG automatic model training and evaluation

#### 2.14 : Screenshots of Job + proof running successfully

Pour automatiser la pipeline complète, nous avons d'abord réinitialisé les volumes et les tables Delta puis commenté la cellule de création SQL afin qu'elle ne relance pas de suppression à chaque exécution. Nous avons ensuite créé le Job Job_ex2 en mode Serverless pointant sur notre notebook, avec un trigger File arrival branché sur /Volumes/labo_datamngt/default/ex_ecg/ et un délai d'attente d'une minute après la dernière modification (Wait after last change = 00h 01m) pour laisser le temps à l'upload complet de chaque lot de fichiers.

![Configuration du Job ex2](img/ex2_job_1.png)

![Configuration du trigger File arrival](img/ex2_job_2.png)

Nous avons d'abord déposé la première partie des enregistrements (fichiers commençant par 1) dans le volume ex_ecg, attendu la fin du premier run, puis ajouté le reste du dataset (fichiers commençant par 2). Comme on le voit dans l'historique ci dessous, les deux exécutions se sont bien lancées automatiquement (By file arrival) et se sont terminées avec le statut Succeeded (3m 4s pour le premier run puis 3m 44s pour le second, ce qui est logique puisque le deuxième lot traite davantage de données dans la couche silver et lors de l'entraînement).

![Preuve d'exécution réussie des deux runs](img/ex2_job_runs.png)

#### 2.15 : SQL Command + Screenshots dashboard

Pour alimenter les graphiques de validation du dashboard, nous avons créé un dataset SQL sur la table labo_datamngt.default.ex_ecg_val_metrics. La requête calcule pour chaque run_id la moyenne et l'écart type des 5 métriques sur les 5 folds, ainsi que les bornes basse et haute (mean - std et mean + std) utilisées pour afficher les bandes d'erreur. La table labo_datamngt.default.ex_ecg_test_metrics a été ajoutée directement comme second dataset sans requête SQL.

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

Sur le dashboard final, on compare facilement les deux runs automatiques (20261216_144010 après la partie 1 et 20261216_144652 après l'ajout de la partie 2) :

* En validation croisée (5 premiers graphiques), l'ajout des patients de la partie 2 fait légèrement progresser la moyenne d'accuracy (environ 0,55 à 0,59), de précision (environ 0,35 à 0,44) et de F1 (environ 0,36 à 0,47), tandis que le ROC AUC reste stable autour de 0,63 et que le recall baisse un peu (environ 0,63 à 0,54). Le point le plus interessant est que les bandes d'erreur se resserrent sur toutes les métriques, ce qui montre que notre modèle devient plus stable d'un fold à l'autre avec davantage de patients.
* Sur le jeu de test (dernier graphique), toutes les courbes montent nettement au deuxième run : le ROC AUC passe d'environ 0,31 à 0,65, l'accuracy de 0,40 à 0,64, la précision de 0,13 à 0,49, le F1 de 0,12 à 0,39 et le recall de 0,12 à 0,32. Comme les 9 patients de test sont fixes entre les deux exécutions, disposer d'un ensemble d'entraînement beaucoup plus varié au second run permet clairement au classifieur de mieux généraliser sur des patients jamais vu.

### Exercise 3 - Image compressing with KMeans

#### 3.10 : Screenshot of Job + proof running successfully

Nous avons créé le job Databricks Job Script Ex3 avec une tache Python qui exécute notre script compress_images.py en passant les parametres -i pour le volume source /Volumes/labo_datamngt/default/ex_reduction_images, -o pour le volume de destination /Volumes/labo_datamngt/default/ex_reduction_images_compressed et -N fixé à 16 couleurs. On a également activé un trigger de type File arrival sur le volume source afin que la compression se declenche automatiquement dès qu'une nouvelle image est ajoutée. Pour tester ce déclenchement, nous avons déposé deux nouvelles images, cheseaux.png et wallpaper.png, dans le volume d'entrée et on constate dans les logs que le job s'est exécuté avec succès en 24 secondes en compressant uniquement ces deux fichiers tout en ignorant les quatre images déjà traitées.

![Configuration de la tâche Python du Job Ex3](img/ex3_job_1.png)

![Configuration du trigger File arrival](img/ex3_job_2.png)

![Historique d'exécution réussie du Job Ex3](img/ex3_job_run_1.png)

![Logs de la tâche compress_images lors du déclenchement par File arrival](img/ex3_job_run_2_logs.png)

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
WITH daily_costs AS (
    SELECT
        f.CustomerKey,
        CAST(d.FullDateAlternateKey AS DATE) AS delivery_date,
        SUM(f.TotalProductCost) AS daily_product_cost
    FROM factinternetsales AS f
    INNER JOIN dimdate AS d
        ON f.DueDateKey = d.DateKey
    GROUP BY
        f.CustomerKey,
        CAST(d.FullDateAlternateKey AS DATE)
)
SELECT
    CustomerKey,
    delivery_date,
    SUM(daily_product_cost) OVER (
        PARTITION BY CustomerKey
        ORDER BY delivery_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS sum_cumulative
FROM daily_costs
ORDER BY CustomerKey, delivery_date;
```

La jointure suit la relation du schéma : `factinternetsales.DueDateKey = dimdate.DateKey`. `FullDateAlternateKey` donne la date lisible, convertie en `DATE`. Nous utilisons donc la date associée à `DueDateKey`, comme indiqué dans la figure.

La CTE `daily_costs` regroupe d'abord toutes les lignes de vente d'un même client à une même date. Le résultat contient ainsi **une ligne par client et par date de livraison**. La fenêtre `PARTITION BY CustomerKey` recommence le cumul pour chaque client ; `ORDER BY delivery_date` impose l'ordre chronologique ; `UNBOUNDED PRECEDING ... CURRENT ROW` inclut toutes ses dates précédentes et la date courante. Cette agrégation préalable évite un cumul partiel lorsque plusieurs ventes ont la même date. Le dernier `ORDER BY` trie l'affichage du résultat.

[Référence : documentation Databricks sur les fenêtres SQL](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-window-functions-frame).


#### 4.2 Databricks dashboards make it possible to publish visualizations into the web. Give the main advantage of performing a visualization on the Web compared to a document (printed report for example). Then describe at least two examples of this advantage.

Le principal avantage est **l'interactivité** : le lecteur peut explorer les données et adapter la visualisation à sa question, alors qu'un rapport imprimé présente des vues fixes choisies par l'auteur.

1. **Filtrer et comparer.** Dans un dashboard comme celui de l'exercice 1, un filtre par État ou par tranche d'âge permettrait de passer du total national à une population précise. Les graphiques liés se mettraient à jour pour comparer les profils sans produire une nouvelle série d'images. Databricks propose des filtres interactifs et le filtrage entre visualisations (*cross-filtering*). [Documentation Databricks : filtres de dashboard](https://docs.databricks.com/aws/en/dashboards/manage/filters/).
2. **Explorer le détail à la demande.** Survoler un point d'un nuage de points peut afficher la ville et ses valeurs exactes dans une infobulle ; zoomer sur une période ou ouvrir une vue détaillée permet d'examiner une anomalie. On conserve une vue d'ensemble lisible et on affiche les détails seulement lorsqu'ils sont utiles, plutôt que de surcharger le graphique de toutes les étiquettes.

Ces possibilités doivent être configurées par l'auteur : une image statique placée sur une page Web ne devient pas interactive simplement parce qu'elle est en ligne.

#### 4.3 Explain what the Shannon communication model (1948) has indirectly brought to the field of data visualization.

Le modèle de Shannon décrit la transmission d'un message d'une source vers une destination, avec un émetteur, un canal, un récepteur et du bruit susceptible d'altérer le signal. Son apport indirect à la visualisation est un **cadre pour penser la transmission de l'information au lecteur**.

Par analogie, les données constituent la source ; le concepteur et le logiciel les encodent en positions, longueurs ou couleurs ; le graphique affiché est le support ; le système visuel du lecteur décode ces signes pour permettre l'interprétation.

Cette perspective invite à préserver l'information utile et à réduire ce qui gêne sa lecture : décorations inutiles, chevauchements, faible contraste ou légendes ambiguës. Par exemple, des barres avec une échelle claire et des unités explicites transmettent plus fidèlement une comparaison que des volumes 3D difficiles à lire. Associer une couleur à une forme ou à une étiquette peut aussi rendre le message plus robuste.

Il s'agit d'une transposition : la théorie de 1948 concerne la transmission de signaux, pas une théorie de la perception ou du sens d'un graphique. Elle ne fournit donc pas, à elle seule, des règles de visualisation.

[Référence : C. E. Shannon, *A Mathematical Theory of Communication*, 1948, introduction et figure 1](https://web.mit.edu/6.441/spring05/reading/shannon1948.pdf).

#### 4.4 A scale has been applied to the time series data of the first diagram in the figure bellow, resulting in the display of the second diagram. Explain what this scale is and describe what information it gives compared to the first diagram.

<img src="img/ex4_4.png" alt="schema_relationnel_4_4" style="width: 70%; height: auto; display: block; margin-left: auto; margin-right: auto;">

La seconde figure utilise une **échelle logarithmique sur l'axe vertical**, tandis que le temps reste sur une échelle linéaire : c'est une représentation **semi-logarithmique**. La croissance exponentielle de la première courbe apparaît alors comme une droite.

Sur une échelle linéaire, des distances verticales égales représentent des différences absolues égales, par exemple 10 à 20 puis 20 à 30. Sur une échelle logarithmique, elles représentent des **rapports égaux**, par exemple 1 à 10 puis 10 à 100 en base 10.

Si `y(t) = A × exp(k × t)`, alors `ln(y(t)) = ln(A) + k × t` : le logarithme transforme cette croissance en relation linéaire. Une pente constante indique donc un **taux de croissance relatif constant**, avec un temps de doublement constant égal à `ln(2) / k` pour `k > 0` ; elle ne signifie pas que la quantité augmente d'un montant fixe à chaque période.

La première figure met surtout en évidence l'explosion des valeurs absolues et écrase visuellement les premières observations. La seconde rend les petites et grandes valeurs plus comparables et facilite la détection d'un changement de rythme par une variation de pente. Les données restent les mêmes ; seule leur représentation change.

La figure n'ayant pas de graduations chiffrées, elle ne permet pas de déterminer la base du logarithme ni un taux numérique. Une échelle logarithmique usuelle nécessite des valeurs strictement positives : zéro et les valeurs négatives ne peuvent pas y être représentés.
