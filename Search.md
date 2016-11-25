## Current solution

Use MariaDB full text search (boolean mode) for English, Finnish, German, French, Spanish. Use %like% for CJK languages.

Designer, design, place, story: only search on name and content columns.

Country, city, tag: only search name column.

## Limitation

- Performance is low when searching CJK languages. (SQL LIKE operation)
- Cannot search tags, address, cities.
- Cannot sort by relevance.
- Boolean mode may match unwanted words while natural language mode cannot match word combinations.
- Do not support fuzzy search.