This tutorial begins expecting participants to have PostgreSQL installed on their local computer. 
We will use `psql` to interact with the PostgreSQL database cluster. 

First step is to connect to PostgreSQL as user postgres. At your command prompt, input:
```
$ sudo su postgres
Password:
```
Provide your computer password. 

At the next prompt:
```
$ psql
Password for user postgres: 
```
Provide the password you specified for user postgres when you installed PostgreSQL. 

You should then see:
```
psql (11.1, server 10.0)  
Type "help" for help.

postgres=#
```
(Your version numbers in the parantheses following psql may be different.) 
You are now connected to PostgreSQL using psql as the user postgres.