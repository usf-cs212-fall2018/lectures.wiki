<br/>
<sup><em>This is part of the larger [[SQL Faculty Demo]] example.</em></sup>

## Select Statements

We will work up to the primary table we want. Lets start with something a little bit less complex first. When working on these, keep in mind there are many ways to write equivalent `SELECT` statements, so your solution may be different from the one given.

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

### Courses Table

Next, lets see if we can create a list of courses and who teaches them:

| course | professors                                                      |
|--------|-----------------------------------------------------------------|
| CS 107 | Jeffrey Johnson, Kristin Jones, David Wolber, Beste Yuksel      |
| CS 110 | Jeffrey Johnson, Alark Joshi, David Wolber, Beste Yuksel        |
| CS 112 | Alark Joshi, EJ Jung, Olga Karpenko, Sami Rollins, David Wolber |
| CS 212 | Sophie Engle, Olga Karpenko, Sami Rollins                       |
| CS 220 | Matthew Malensek, Peter Pacheco                                 |
| CS 221 | Vahab Pournaghshband                                            |
| CS 245 | David Brizan, EJ Jung, Olga Karpenko                            |
| CS 315 | Greg Benson, Peter Pacheco                                      |
| CS 326 | Greg Benson, Matthew Malensek                                   |
| CS 336 | Vahab Pournaghshband                                            |
| CS 345 | Kristin Jones, Terence Parr                                     |
| CS 360 | Sophie Engle, Alark Joshi                                       |
| CS 411 | Peter Pacheco                                                   |
| CS 490 | Jeffrey Johnson, Olga Karpenko, Beste Yuksel                    |


<details>
<summary>See Answer.</summary>

```sql
SELECT
course,
GROUP_CONCAT(
	CONCAT(first, ' ', last)
	ORDER BY last
	SEPARATOR ', '
	) AS 'professors'
FROM faculty_courses
NATURAL LEFT OUTER JOIN faculty_names
GROUP BY course
ORDER BY course, last;
```
</details><br/>

### Pending

Pending

<br/>
<sup><em> ⬅️ Back to the [[SQL Faculty Demo]] example.</em></sup>