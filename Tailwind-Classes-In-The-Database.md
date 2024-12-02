You will need at some point to add the tailwind classes that are in the html content within the database.

Below is an example sql query to list all css classes found in the `page_html` table:

```psql
WITH class_extraction AS (
    SELECT unnest(regexp_matches(html, 'class="([^"]*)"', 'g')) AS classes
    FROM page_html
)
SELECT DISTINCT unnest(string_to_array(classes, ' ')) AS class
FROM class_extraction
ORDER BY class;
```