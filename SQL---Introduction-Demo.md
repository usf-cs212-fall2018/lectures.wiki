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

First, `ssh` into one of the CS lab computers and run `mysql`. 

```bash
ssh [csuser]@stargate.cs.usfca.edu
rusers -a
ssh [csuser]@[labcomputer].cs.usfca.edu
mysql -h sql.cs.usfca.edu -u [sqluser] -D [sqluser] -p
```

Replace `[csuser]` with your CS/USF username. Use the command `rusers -a` to determine which lab computers are free after you log on to `stargate`, and replace `[labcomputer]` with that value. 

See [Database Accounts](https://usfca.instructure.com/courses/1579367/pages/database-accounts) for your assigned SQL database account for this course, and replace `[sqluser]` with your assigned username. In this class, the database will always be the same as your username.

You will be prompted for your password. Remember, you will not see the characters you type for your password for privacy reasons.

## Creating Tables


