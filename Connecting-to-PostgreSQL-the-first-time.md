This tutorial begins expecting participants to have PostgreSQL installed on their local computer. 
We will use `psql` to interact with the PostgreSQL database cluster. 

First step is to connect to PostgreSQL as user postgres. At your command prompt, input:
```
$ sudo su postgres
Password:
```
Provide your password. 

At the next prompt:
```
$ psql
Password for user postgres: 
```
Provide your password. 

You should then see:
```
psql (11.1, server 10.0)  
Type "help" for help.

postgres=#
```
You are now connected to PostgreSQL using psql as the user postgres.