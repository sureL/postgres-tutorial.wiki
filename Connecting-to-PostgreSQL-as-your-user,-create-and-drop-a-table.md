```
Jennifers-MacBook-Pro-3:~ jennifer$ psql tutorial
Password for user jennifer: 
```
Input your password. You will then see:
```
psql (11.1, server 10.0)
Type "help" for help.

tutorial=# 
```
Let's start by asking what tables exist in our database. We haven't made any yet so we expect there to be none. 
```
tutorial=# \dt
Did not find any relations.
```

Ok, let's make a table:
```
tutorial=# create table test(test_field text);
CREATE TABLE
```

Let's see if our table is returned when we check the database tables:
```
tutorial=# \dt
        List of relations
 Schema | Name | Type  |  Owner   
--------+------+-------+----------
 public | test | table | jennifer
```


Cool. Let's see how big the table is:
```
tutorial=# \dt+
                      List of relations
 Schema | Name | Type  |  Owner   |    Size    | Description 
--------+------+-------+----------+------------+-------------
 public | test | table | jennifer | 8192 bytes | 
(1 row)
```

Now let's delete the table.
```
tutorial=# drop table test;
DROP TABLE
```

And check that it is really gone:

```
tutorial=# \dt
Did not find any relations.
```
