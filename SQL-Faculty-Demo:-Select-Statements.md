<br/>
<sup><em>This is part of the larger [[SQL Faculty Demo]] example.</em></sup>

## Select Statements

We will work up to the primary table we want. Lets start with something a little bit less complex first. 

### Twitter Table

See if you can re-create the following table with a `SELECT` statement:

| name             | twitter          |
|------------------|------------------|
| Greg Benson      | @gregorydbenson  |
| David Brizan     | @davidguybrizan  |
| Sophie Engle     | @sjengle         |
| Alark Joshi      | @alark           |
| Matthew Malensek | @MatthewMalensek |
| Terence Parr     | @the_antlr_guy   |
| Sami Rollins     | @samirollins     |
| David Wolber     | @wolberd         |
| Beste Yuksel     | @BesteFYuksel    |


<details>
<summary>See Answer.</summary>

```sql
SELECT
CONCAT(first, ' ', last) AS 'name',
CONCAT('@', twitterid) AS 'twitter'
FROM faculty_names
NATURAL JOIN faculty_twitter
ORDER BY faculty_names.last;
```
</details><br/>

### Pending

Pending

### Pending

Pending

<br/>
<sup><em> ⬅️ Back to the [[SQL Faculty Demo]] example.</em></sup>