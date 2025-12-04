## Steps
1. Get the ID from the subquest you want to translate. On the example, we will search `隠れ家で暮らす人々` that will return an ID `34010`.
    * Depending on the language you are using will depend the database you will use. On the example below, the query was used with the Japanese database, and in the next queries, was changed to the English database.
2. Replace the ID on `quest.Key = "<subquest_ID>"`, i.e., `quest.Key = "34010"`.
3. Replace the ID on `simpleeventchoice.QuestUnion LIKE "questsimpleventsequence:<subquest_ID>%"`, i.e., `simpleeventchoice.QuestUnion LIKE "questsimpleventsequence:34010%"`.
>[!NOTE]
> If you are using [SQLiteStudio](https://sqlitestudio.pl/), set the cursor on any part of the query you want to execute, then click on the `Execute query` button (next to the database selection) to run the query.

>[!TIP]
> The returned data can be changed at will. Since many cells will be repeated due to many `tasks` on subquest, if you change only one of the repeated ones, as you commit the change, it will change every cell that contained that text.

## Query
```sql
-- Get ID from selected subquest
SELECT 
    Key,
    Name
FROM
    quest
WHERE
    quest.Name = "隠れ家で暮らす人々";
-- Get subquest name, descriptions and objectives
SELECT
    quest.Key,
    quest.Name,
    quest.Desc,
    quest.CompletedDesc,
    questsequence.TaskName,
    questparalleltodo.Task
FROM
    quest
INNER JOIN
    questsequence ON quest.Key = questsequence.Key
LEFT JOIN
    questparalleltodo ON questsequence.Key = questparalleltodo.Key
WHERE
    quest.Key = "34010"
ORDER BY 
    questsequence.Key2,
    questparalleltodo.Key3;
-- Get subquest question
SELECT
    simpleeventchoice.Key,
    simpleeventchoice.ChoiceMessage,
    simpleeventchoiceset.ChoiceMessage AS Question
FROM
    simpleeventchoice
INNER JOIN
    simpleeventchoiceset ON simpleeventchoice.Key = simpleeventchoiceset.Key
WHERE
    simpleeventchoice.QuestUnion LIKE "questsimpleventsequence:34010%";
```