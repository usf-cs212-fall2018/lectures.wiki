# Introduction to SQL

This demo will introduce various basic SQL concepts and statements via example. The tables we will be building in this demo are similar to:

| userid | name |
|:------:|:-----|
| 1 | Cathy |
| 2 | Alice |
| 3 | Emily |
| 4 | Billy |
| 5 | David |

| id | area | number   | description | userid |
|:--:|:----:|:--------:|:------------|:------:|
| 1  | 555  | 111-1111 | Work        | 1      |
| 2  | 555  | 222-2222 | Cell        | 1      |
| 3  | 555  | 333-3333 | Home        | 2      |
| 4  | 555  | 444-4444 | Home        | 4      |
| 5  | 555  | 555-5555 | Cell        | 5      |

The exact tables will depend on which point you are at in the demo script.

## Getting Started

First, log into one of the CS lab computers. See the [Using CS Lab Computers](https://usf-cs212-fall2018.github.io/guides/using-cs-lab-computers.html) guide for details.

Then, you will need to run the `mysql` command to connect to the SQL database on campus. The command looks like:

```
mysql -h sql.cs.usfca.edu -u user# -D user# -p
```

Here is what each part means:

  - The `mysql` part runs the MySQL command-line tool.
  - The `-h sql.cs.usfca.edu` specifies the hostname of our database server. You can actually type `-h sql` and the `cs.usfca.edu` part will be assumed since you are on the CS lab network.
  - The `-u user#` part will specify the database account username. This is **different** from your CS or USF usernames. See the [Database Accounts](https://usfca.instructure.com/courses/1579367/pages/database-accounts) page for your assigned database account and replace `user#` with your database username.
  - The `-D user#` part specifies the specific database to use. You only have one database for this class, and it has the same name as your database account username.
  - The `-p` at the end will cause `mysql` to prompt you for a password once you hit <kdb>Enter</kbd>. You can find your password on the [Database Accounts](https://usfca.instructure.com/courses/1579367/pages/database-accounts) page. Remember, you will not see the characters you type for your password for privacy reasons.

You will use this command a lot for this class, so you may want to [create an alias](https://usf-cs212-fall2018.github.io/guides/homework-testing.html#bonus-aliases) as a shortcut.

## Creating Tables

Now, we can start creating our tables. Start by creating a `demo_users` table. Each user should have a unique id, which will be the primary key of the table. In this case, we will just automatically increment the id value every time we insert into the table. Copy/paste the following at the prompt:

```sql
CREATE TABLE demo_users (
id INTEGER NOT NULL AUTO_INCREMENT PRIMARY KEY,
name VARCHAR(15) NOT NULL );
```

You will see output similar to the snippet below. Notice that the `mysql>` text is the actual prompt, and the `->` symbol indicates a multi-line command and appears automatically after you press <kbd>Enter</kbd>. You will also get a status message after each command. In this case, we see that the query was okay. If there was an issue, you’ll see an error instead.

```sql
mysql> CREATE TABLE demo_users (
    -> id INTEGER NOT NULL AUTO_INCREMENT PRIMARY KEY,
    -> name VARCHAR(15) NOT NULL );
Query OK, 0 rows affected (0.12 sec)
```

Verify that the `demo_users` table was created correctly with the `SHOW TABLES` and `DESCRIBE` statements. Below gives both the statements and the expected output, so make sure not to copy/paste the output into the `mysql` prompt:

```sql
SHOW TABLES;
```

```sql
+-------------------+
| Tables_in_user104 |
+-------------------+
| demo_users        |
+-------------------+
1 row in set (0.00 sec)
```

```sql
DESCRIBE demo_users;
```

```sql
+-------+-------------+------+-----+---------+----------------+
| Field | Type        | Null | Key | Default | Extra          |
+-------+-------------+------+-----+---------+----------------+
| id    | int(11)     | NO   | PRI | NULL    | auto_increment |
| name  | varchar(15) | NO   |     | NULL    |                |
+-------+-------------+------+-----+---------+----------------+
2 rows in set (0.00 sec)
```

If all looks good, then we can start inserting values into our table. We can insert multiple values at once using the following syntax:

```sql
INSERT INTO demo_users (name) VALUES
('Cathy'), ('Alice'), ('Emily'), ('Billy'), ('David');
```

To see all of the rows you entered into your table, use the `SELECT * FROM demo_users` statement:

```sql
SELECT * FROM demo_users;
```

```sql
+----+-------+
| id | name  |
+----+-------+
|  1 | Cathy |
|  2 | Alice |
|  3 | Emily |
|  4 | Billy |
|  5 | David |
+----+-------+
5 rows in set (0.00 sec)
```

To sort the rows, use the `ORDER BY` clause:

```sql
SELECT * FROM demo_users ORDER BY name ASC;
```

```sql
+----+-------+
| id | name  |
+----+-------+
|  2 | Alice |
|  4 | Billy |
|  1 | Cathy |
|  5 | David |
|  3 | Emily |
+----+-------+
5 rows in set (0.00 sec)
```

Use the `DESC` keyword if you want to sort in descending order instead.

Now, create the `demo_phones` table:

```sql
CREATE TABLE demo_phones (
id INTEGER NOT NULL AUTO_INCREMENT PRIMARY KEY, 
area CHAR(3) NOT NULL DEFAULT '555',
number CHAR(8) NOT NULL,
description VARCHAR(15),
userid INTEGER NOT NULL);
```

Make sure everything looks right. You can combine two statements together as long as you have the `;` semi-colons in the right places:

```sql
SHOW TABLES; DESCRIBE demo_phones;
```

```sql
+-------------------+
| Tables_in_user104 |
+-------------------+
| demo_phones       |
| demo_users        |
+-------------------+
2 rows in set (0.00 sec)

+-------------+-------------+------+-----+---------+----------------+
| Field       | Type        | Null | Key | Default | Extra          |
+-------------+-------------+------+-----+---------+----------------+
| id          | int(11)     | NO   | PRI | NULL    | auto_increment |
| area        | char(3)     | NO   |     | 555     |                |
| number      | char(8)     | NO   |     | NULL    |                |
| description | varchar(15) | YES  |     | NULL    |                |
| userid      | int(11)     | NO   |     | NULL    |                |
+-------------+-------------+------+-----+---------+----------------+
5 rows in set (0.01 sec)
```

Now, time to insert a row into this table. This time, lets insert 1 row at a time:

```sql
INSERT INTO demo_phones
(area, number, description, userid)
VALUES ('555', '111-1111', 'Work', 1);
```

When inserting, you can mix up the order of the columns:

```sql
INSERT INTO demo_phones
(userid, area, number, description) 
VALUES (1, '555', '222-2222', 'Cell');
```

When inserting, you can take advantage of the default value for area:

```sql
INSERT INTO demo_phones 
(number, description, userid) 
VALUES ('333-3333', 'Home', 2);
```

You can verify the default value did get set correctly by looking at only the last row:

```sql
SELECT * FROM demo_phones WHERE id=3;
```

```sql
+----+------+----------+-------------+--------+
| id | area | number   | description | userid |
+----+------+----------+-------------+--------+
|  3 | 555  | 333-3333 | Home        |      2 |
+----+------+----------+-------------+--------+
1 row in set (0.00 sec)
```

You can also insert a `NULL` into the description column:

```sql
INSERT INTO demo_phones
(area, number, description, userid) 
VALUES ('555', '444-4444', null, 4);
```

You can skip specifying the columns, but then you have to provide all columns (including ones that are `AUTO_INCREMENT`, may be `NULL`, or have default values):

```sql
INSERT INTO demo_phones
VALUES (5, '555', '555-5555', 'Cell', 5);
```

Lets make sure everything looks right so far:

```sql
SELECT * FROM demo_phones;
```

```sql
+----+------+----------+-------------+--------+
| id | area | number   | description | userid |
+----+------+----------+-------------+--------+
|  1 | 555  | 111-1111 | Work        |      1 |
|  2 | 555  | 222-2222 | Cell        |      1 |
|  3 | 555  | 333-3333 | Home        |      2 |
|  4 | 555  | 444-4444 | NULL        |      4 |
|  5 | 555  | 555-5555 | Cell        |      5 |
+----+------+----------+-------------+--------+
5 rows in set (0.00 sec)
```

Actually, lets get rid of that `NULL` value. We can update a row as follows:

```sql
UPDATE demo_phones
SET description='Home' 
WHERE ISNULL(description);
```

You should see the following messages, indicating 1 row was changed:

```sql
Query OK, 1 row affected (0.08 sec)
Rows matched: 1  Changed: 1  Warnings: 0
```

Now to double-check our work:

```sql
SELECT * FROM demo_phones WHERE id=4;
```

```sql
+----+------+----------+-------------+--------+
| id | area | number   | description | userid |
+----+------+----------+-------------+--------+
|  4 | 555  | 444-4444 | Home        |      4 |
+----+------+----------+-------------+--------+
1 row in set (0.00 sec)
```

## Joining Data

It would be nice if we could see the names associated with each phone number. A simple way to combine tables is:

```sql
SELECT * FROM demo_users, demo_phones;
```

```sql
+----+-------+----+------+----------+-------------+--------+
| id | name  | id | area | number   | description | userid |
+----+-------+----+------+----------+-------------+--------+
|  1 | Cathy |  1 | 555  | 111-1111 | Work        |      1 |
|  2 | Alice |  1 | 555  | 111-1111 | Work        |      1 |
|  3 | Emily |  1 | 555  | 111-1111 | Work        |      1 |
|  4 | Billy |  1 | 555  | 111-1111 | Work        |      1 |
|  5 | David |  1 | 555  | 111-1111 | Work        |      1 |
|  1 | Cathy |  2 | 555  | 222-2222 | Cell        |      1 |
|  2 | Alice |  2 | 555  | 222-2222 | Cell        |      1 |
...
```

However, this is not what we want. It performs something similar to a cross product. We could filter out the undesired rows follows:

```sql
SELECT * FROM demo_users, demo_phones
WHERE demo_users.id = demo_phones.userid;
```

We use the `WHERE` constraint to only show those rows where the `id` columns match. The resulting output should be:

```sql
+----+-------+----+------+----------+-------------+--------+
| id | name  | id | area | number   | description | userid |
+----+-------+----+------+----------+-------------+--------+
|  1 | Cathy |  1 | 555  | 111-1111 | Work        |      1 |
|  1 | Cathy |  2 | 555  | 222-2222 | Cell        |      1 |
|  2 | Alice |  3 | 555  | 333-3333 | Home        |      2 |
|  4 | Billy |  4 | 555  | 444-4444 | Home        |      4 |
|  5 | David |  5 | 555  | 555-5555 | Cell        |      5 |
+----+-------+----+------+----------+-------------+--------+
```

We can even filter by multiple criteria:

```sql
SELECT * FROM demo_users, demo_phones 
WHERE demo_users.id = demo_phones.userid 
AND description = 'Cell';
```

You should see the following output:

```sql
+----+-------+----+------+----------+-------------+--------+
| id | name  | id | area | number   | description | userid |
+----+-------+----+------+----------+-------------+--------+
|  1 | Cathy |  2 | 555  | 222-2222 | Cell        |      1 |
|  5 | David |  5 | 555  | 555-5555 | Cell        |      5 |
+----+-------+----+------+----------+-------------+--------+
```

Rather than creating a bunch of rows and then filtering out invalid rows, we can use an `INNER JOIN` operation instead on the `userid` and `id` columns. The statement and the expected output are:

```sql
SELECT * FROM demo_users
INNER JOIN demo_phones
ON demo_phones.userid = demo_users.id;
```

```sql
+----+-------+----+------+----------+-------------+--------+
| id | name  | id | area | number   | description | userid |
+----+-------+----+------+----------+-------------+--------+
|  1 | Cathy |  1 | 555  | 111-1111 | Work        |      1 |
|  1 | Cathy |  2 | 555  | 222-2222 | Cell        |      1 |
|  2 | Alice |  3 | 555  | 333-3333 | Home        |      2 |
|  4 | Billy |  4 | 555  | 444-4444 | Home        |      4 |
|  5 | David |  5 | 555  | 555-5555 | Cell        |      5 |
+----+-------+----+------+----------+-------------+--------+
```

The order of columns for the `ON` clause does not change the rows, but does change the order of the columns:

```sql
SELECT * FROM demo_phones
INNER JOIN demo_users
ON demo_users.id = demo_phones.userid;
```

```sql
+----+------+----------+-------------+--------+----+-------+
| id | area | number   | description | userid | id | name  |
+----+------+----------+-------------+--------+----+-------+
|  1 | 555  | 111-1111 | Work        |      1 |  1 | Cathy |
|  2 | 555  | 222-2222 | Cell        |      1 |  1 | Cathy |
|  3 | 555  | 333-3333 | Home        |      2 |  2 | Alice |
|  4 | 555  | 444-4444 | Home        |      4 |  4 | Billy |
|  5 | 555  | 555-5555 | Cell        |      5 |  5 | David |
+----+------+----------+-------------+--------+----+-------+
```

We can specify which columns we want displayed:

```sql
SELECT name, area, number, description FROM demo_users
INNER JOIN demo_phones
ON demo_users.id = demo_phones.userid;
```

```sql
+-------+------+----------+-------------+
| name  | area | number   | description |
+-------+------+----------+-------------+
| Cathy | 555  | 111-1111 | Work        |
| Cathy | 555  | 222-2222 | Cell        |
| Alice | 555  | 333-3333 | Home        |
| Billy | 555  | 444-4444 | Home        |
| David | 555  | 555-5555 | Cell        |
+-------+------+----------+-------------+
```

We can skip the `ON` clause with a `NATURAL JOIN` instead of an `INNER JOIN`:

```sql
SELECT * FROM demo_phones
NATURAL JOIN demo_users;
```

```sql
+----+------+----------+-------------+--------+-------+
| id | area | number   | description | userid | name  |
+----+------+----------+-------------+--------+-------+
|  1 | 555  | 111-1111 | Work        |      1 | Cathy |
|  2 | 555  | 222-2222 | Cell        |      1 | Alice |
|  3 | 555  | 333-3333 | Home        |      2 | Emily |
|  4 | 555  | 444-4444 | Home        |      4 | Billy |
|  5 | 555  | 555-5555 | Cell        |      5 | David |
+----+------+----------+-------------+--------+-------+
```

Oh no! Notice the number for `Alice` is now incorrect. The `NATURAL JOIN` joined on `id` in both tables instead of `userid`. To make this work, we have to fix our table as follows:

```sql
ALTER TABLE demo_users CHANGE id userid INTEGER;
```

Now we can see the new column name:

```sql
DESCRIBE demo_users;
```

```sql
+--------+-------------+------+-----+---------+-------+
| Field  | Type        | Null | Key | Default | Extra |
+--------+-------------+------+-----+---------+-------+
| userid | int(11)     | NO   | PRI | 0       |       |
| name   | varchar(15) | NO   |     | NULL    |       |
+--------+-------------+------+-----+---------+-------+
```

And our natural join works as expected:

```sql
SELECT * FROM demo_phones 
NATURAL JOIN demo_users;
```

```sql
+--------+----+------+----------+-------------+-------+
| userid | id | area | number   | description | name  |
+--------+----+------+----------+-------------+-------+
|      1 |  1 | 555  | 111-1111 | Work        | Cathy |
|      1 |  2 | 555  | 222-2222 | Cell        | Cathy |
|      2 |  3 | 555  | 333-3333 | Home        | Alice |
|      4 |  4 | 555  | 444-4444 | Home        | Billy |
|      5 |  5 | 555  | 555-5555 | Cell        | David |
+--------+----+------+----------+-------------+-------+
```

There are also `OUTER JOIN`s. Inner joins only include rows where both tables match. An outer join will include all rows from the outer table, and show the matches from the other table. If there is not a match, you will see a `NULL` value:

```sql
SELECT * FROM demo_users
LEFT OUTER JOIN demo_phones
ON demo_users.userid = demo_phones.userid;
```

```sql
+--------+-------+------+------+----------+-------------+--------+
| userid | name  | id   | area | number   | description | userid |
+--------+-------+------+------+----------+-------------+--------+
|      1 | Cathy |    1 | 555  | 111-1111 | Work        |      1 |
|      1 | Cathy |    2 | 555  | 222-2222 | Cell        |      1 |
|      2 | Alice |    3 | 555  | 333-3333 | Home        |      2 |
|      4 | Billy |    4 | 555  | 444-4444 | Home        |      4 |
|      5 | David |    5 | 555  | 555-5555 | Cell        |      5 |
|      3 | Emily | NULL | NULL | NULL     | NULL        |   NULL |
+--------+-------+------+------+----------+-------------+--------+
```

And, of course, we can make those joins `NATURAL` to save some typing:

```sql
SELECT * FROM demo_users
NATURAL LEFT OUTER JOIN demo_phones;
```

```sql
+--------+-------+------+------+----------+-------------+
| userid | name  | id   | area | number   | description |
+--------+-------+------+------+----------+-------------+
|      1 | Cathy |    1 | 555  | 111-1111 | Work        |
|      1 | Cathy |    2 | 555  | 222-2222 | Cell        |
|      2 | Alice |    3 | 555  | 333-3333 | Home        |
|      4 | Billy |    4 | 555  | 444-4444 | Home        |
|      5 | David |    5 | 555  | 555-5555 | Cell        |
|      3 | Emily | NULL | NULL | NULL     | NULL        |
+--------+-------+------+------+----------+-------------+
```

There is a `RIGHT OUTER JOIN` too, but we don’t have anything extra to display. Lets add an extra
row so that we see how `RIGHT OUTER JOIN` works:

```sql
INSERT INTO demo_phones (number, userid)
VALUES ('777-7777', 6);
```

Now for the `RIGHT OUTER JOIN`:

```sql
SELECT * FROM demo_users
NATURAL RIGHT OUTER JOIN demo_phones;
```

```sql
+--------+----+------+----------+-------------+-------+
| userid | id | area | number   | description | name  |
+--------+----+------+----------+-------------+-------+
|      1 |  1 | 555  | 111-1111 | Work        | Cathy |
|      1 |  2 | 555  | 222-2222 | Cell        | Cathy |
|      2 |  3 | 555  | 333-3333 | Home        | Alice |
|      4 |  4 | 555  | 444-4444 | Home        | Billy |
|      5 |  5 | 555  | 555-5555 | Cell        | David |
|      6 |  6 | 555  | 777-7777 | NULL        | NULL  |
+--------+----+------+----------+-------------+-------+
```

We can get a full outer join using the `UNION` operation:

```sql
SELECT * FROM demo_users
LEFT OUTER JOIN demo_phones
ON demo_users.userid = demo_phones.userid
UNION
SELECT * FROM demo_users
RIGHT OUTER JOIN demo_phones
ON demo_users.userid = demo_phones.userid;
```

```sql
+--------+-------+------+------+----------+-------------+--------+
| userid | name  | id   | area | number   | description | userid |
+--------+-------+------+------+----------+-------------+--------+
|      1 | Cathy |    1 | 555  | 111-1111 | Work        |      1 |
|      1 | Cathy |    2 | 555  | 222-2222 | Cell        |      1 |
|      2 | Alice |    3 | 555  | 333-3333 | Home        |      2 |
|      4 | Billy |    4 | 555  | 444-4444 | Home        |      4 |
|      5 | David |    5 | 555  | 555-5555 | Cell        |      5 |
|      3 | Emily | NULL | NULL | NULL     | NULL        |   NULL |
|   NULL | NULL  |    6 | 555  | 777-7777 | NULL        |      6 |
+--------+-------+------+------+----------+-------------+--------+
```

There are other operations, like CONCAT:

```sql
SELECT userid, name,
CONCAT('(', area, ') ', number)
FROM demo_users
NATURAL LEFT OUTER JOIN demo_phones 
ORDER BY name;
```

The results are as follows. Note the column names, which will be how we access results later when we connect this to Java.

```sql
+--------+-------+---------------------------------+
| userid | name  | CONCAT('(', area, ') ', number) |
+--------+-------+---------------------------------+
|      2 | Alice | (555) 333-3333                  |
|      4 | Billy | (555) 444-4444                  |
|      1 | Cathy | (555) 111-1111                  |
|      1 | Cathy | (555) 222-2222                  |
|      5 | David | (555) 555-5555                  |
|      3 | Emily | NULL                            |
+--------+-------+---------------------------------+
```

For a better column name, use the `AS` clause:

```sql
SELECT userid, name,
CONCAT('(', area, ') ', number) AS phone 
FROM demo_users
NATURAL LEFT OUTER JOIN demo_phones 
ORDER BY name;
```

```sql
+--------+-------+----------------+
| userid | name  | phone          |
+--------+-------+----------------+
|      2 | Alice | (555) 333-3333 |
|      4 | Billy | (555) 444-4444 |
|      1 | Cathy | (555) 111-1111 |
|      1 | Cathy | (555) 222-2222 |
|      5 | David | (555) 555-5555 |
|      3 | Emily | NULL           |
+--------+-------+----------------+
```

We can also use aggregate functions in combination with `GROUP BY` to do some interesting things:

```sql
SELECT name, description, 
count(number) AS 'phone numbers' 
FROM demo_users
NATURAL LEFT OUTER JOIN demo_phones 
GROUP BY name;
```

```sql
+-------+-------------+---------------+
| name  | description | phone numbers |
+-------+-------------+---------------+
| Alice | Home        |             1 |
| Billy | Home        |             1 |
| Cathy | Work        |             2 |
| David | Cell        |             1 |
| Emily | NULL        |             0 |
+-------+-------------+---------------+
```

This is especially useful for calculating averages, maximums, etc.

## Enforcing Relationships

[[SQL Intro Demo:: Enforcing Relationships]]