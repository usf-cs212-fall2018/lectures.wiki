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

Verify that the `demo_users` table was created correctly with the `SHOW TABLES` and `DESCRIBE` statements. Below gives both the statements and the expected output, so make sure not to copy/paste the `mysql>` text our output:

```sql
mysql> SHOW TABLES;
+-------------------+
| Tables_in_user104 |
+-------------------+
| demo_users        |
+-------------------+
1 row in set (0.00 sec)

mysql> DESCRIBE demo_users;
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
mysql> SELECT * FROM demo_users;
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

```
mysql> SELECT * FROM demo_users ORDER BY name ASC;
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