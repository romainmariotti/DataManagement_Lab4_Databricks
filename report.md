# Practical Work 3 - Databricks : Report 

Group Members: FirstName1 LastName1, FirstName2 LastName2, ...

## Submission steps

1. Insert the group members names just bellow the title.
2. Export the Notebook files from Databricks in `HTML` format once completed with the cell outputs.
3. Place them in the folder `export`.
4. Correct if needed the links in the section [Exported Notebooks](#exported-notebooks).
5. Answer to the questions in the section [Questions](#questions).

## Exported Notebooks

1. [Exercise 1 - National Statistics](/export/exercise1.html)
3. [Exercise 2 - ECG automatic model training and evaluation](/export/exercise2.html)
4. [Exercise 3 - Image compressing with KMeans](export/exercise3.html) 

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

*TODO*

#### Exercise 1.2.2

- Explain the limitations of the threshold choice, and of computing the total distance as the simple sum of the three distances.
- Levenshtein counts the edits between two spellings, but names are more than strings. When a patient gives their name orally at registration, staff may write it down as they hear it. For example, the same patient could be recorded as “Caitlin” in one state and “Katelyn” in another, or as “Wright” and “Rite”. They sound alike but the spelling differs a lot and Levenshtein would fail. Describe, without implementing it, an approach that could handle this issue.
- The exercise assumes duplicates only come in pairs. Now suppose a patient was seen in three states, A, B and C, and so has three records. Without implementing it, picture the the problem as a graph. 
    - What are the nodes and edges?
    - What does the list of matched pairs represent?
    - How could this graph be used to assign one identifier per patient?

*TODO*

#### Exercise 1.2.3

- Explain the difference between direct identifiers, quasi-identifiers and sensitive attributes.
- Why is it not enough to simply to simply delete the columns containing the patients name? Read about and explain the concept of k-anonymity and give a combination of non-name columns that could single out a patient.

*TODO*

#### Exercise 1.4

##### Exercise 1.4 - Q1
- Add a screenshot of the scatter plot below.

- Answer the following questions:
    - Which 3 cities are clearly understaffed?

*TODO*

##### Exercise 1.4 - Q2
- Add a screenshot of the heat map below.

- Answer the following questions:
    - Darker cells show where the demand comes from. Comparing rows shows whether the same age groups dominate in every state. Which 2 age bands account for the most care hours? Give their values.
    - Is the pattern the same in every state? Discuss any outliers.

*TODO*

##### Exercise 1.4 - Q3
- Add a screenshot of the bar chart below.

- Answer the following question:
    - Administrative work accounts for most care hours in every state. Is that realistic? Look at a few DESCRIPTION values classified as Administrative, and explain why ai_classify may have assigned them to this category.

*TODO*

### Exercise 2 - ECG automatic model training and evaluation

#### 2.14 : Screenshots of Job + proof running successfully

*TODO*

#### 2.15 : SQL Command + Screenshots dashboard

```sql
-- TODO ADD HERE SQL COMMAND
```

*TODO ADD HERE SCREENSHOTS*

### Exercise 3 - Image compressing with KMeans

#### 3.10 : Screenshot of Job + proof running successfully

*TODO*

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

*TODO*

#### 4.3 Explain what the Shannon communication model (1948) has indirectly brought to the field of data visualization.

*TODO*

#### 4.4 A scale has been applied to the time series data of the first diagram in the figure bellow, resulting in the display of the second diagram. Explain what this scale is and describe what information it gives compared to the first diagram.

<img src="img/ex4_4.png" alt="schema_relationnel_4_4" style="width: 70%; height: auto; display: block; margin-left: auto; margin-right: auto;">


*TODO*