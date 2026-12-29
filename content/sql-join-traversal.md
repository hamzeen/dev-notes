---
title: SQL JOIN Traversal
slug: sql-join-traversal
category: X-SQL
summary: Follow each category and todo through a LEFT JOIN and a RIGHT JOIN to see why they return four and five rows.
keywords: [sql, join traversal, left join, right join, outer join, null, category, todo]
---

Both queries match `category.id` to `todo.category_id`. **LEFT JOIN keeps every category. RIGHT JOIN keeps every todo.** The side you keep depends on the order of the tables in `FROM` and `JOIN`.

### Source Tables

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 310px), 1fr)); column-gap: 24px;">
<div>

**Left table — `category`**

| id | name |
| ---: | --- |
| 1 | Work |
| 2 | Personal |
| 3 | Shopping |

</div>
<div>

**Right table — `todo`**

| id | category_id |
| ---: | ---: |
| 101 | 1 |
| 102 | 2 |
| 103 | **NULL** |
| 104 | 1 |
| 105 | **NULL** |

</div>
</div>

Notice that Work has two todos, Shopping has none, and todos 103 and 105 have no category.

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 310px), 1fr)); column-gap: 24px;">
<div style="display: grid; grid-template-rows: subgrid; grid-row: span 6; align-items: start; min-width: 0;">

### LEFT JOIN — Keep Every Category

```sql
SELECT c.name,
       t.id AS todo_id
FROM category c
LEFT JOIN todo t
  ON c.id = t.category_id
ORDER BY c.id, t.id;
```

Read one **category** at a time. Each matching todo produces a row. If there are no matches, keep the category and fill in `NULL` for the todo.

| Category | Output (name, todo_id) |
| --- | --- |
| **1. Work**<br>Two matches | `Work, 101`<br>`Work, 104` |
| **2. Personal**<br>One match | `Personal, 102` |
| **3. Shopping**<br>No match | `Shopping, NULL` |

**Result — 4 rows.** Work appears twice. Todos 103 and 105 have no matching category, so they drop out.

| name | todo_id |
| --- | ---: |
| Work | 101 |
| Work | 104 |
| Personal | 102 |
| Shopping | **NULL** |

</div>
<div style="display: grid; grid-template-rows: subgrid; grid-row: span 6; align-items: start; min-width: 0;">

### RIGHT JOIN — Keep Every Todo

```sql
SELECT t.id AS todo_id,
       c.name
FROM category c
RIGHT JOIN todo t
  ON c.id = t.category_id
ORDER BY t.id;
```

Read one **todo** at a time. A `NULL` category ID cannot match a category through `=`. The todo still appears, with `NULL` for the category name.

| Todo | Output (todo_id, name) |
| --- | --- |
| **101** → Category 1 | `101, Work` |
| **102** → Category 2 | `102, Personal` |
| **103** → No match | `103, NULL` |
| **104** → Category 1 | `104, Work` |
| **105** → No match | `105, NULL` |

**Result — 5 rows.** Each todo matches at most one category because `category.id` is unique. Shopping drops out because no todo points to it.

| todo_id | name |
| ---: | --- |
| 101 | Work |
| 102 | Personal |
| 103 | **NULL** |
| 104 | Work |
| 105 | **NULL** |

</div>
</div>

The steps illustrate the logical result. The database can choose a different execution plan. The `ORDER BY` clauses ensure the rows appear in the order shown.
