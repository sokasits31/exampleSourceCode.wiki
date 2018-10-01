### Get into mysql
$ mysql -u root -p

then

enter password:student

then ok to run commands.  For example...
mysql>show databases;

Use quit to leave.  For example...

mysql>quit

### How to create a database
mysql> CREATE DATABASE sample;

     
       
1. Select the database you just created. 

        mysql> use sample
    
1. Create the user table.
    
        mysql> create table user
               (
                 id int auto_increment
                   primary key,
                 first_name varchar(25) null,
                 last_name varchar(30) null,
                 user_name varchar(15) null,
                 password varchar(30) null,
                 date_of_birth date null,
                 constraint users_user_name_uindex
                 unique (user_name)
               );

1. Populate the user table. 

        insert into user values (1, 'Joe', 'Coyne', 'jcoyne', 'supersecret1', '1964/04/01');
        insert into user values (2, 'Fred', 'Hensen', 'fhensen', 'supersecret2', '1988/05/08');
        insert into user values (3, 'Barney', 'Curry', 'bcurry', 'supersecret3',  '1947/11/11');
        insert into user values (4, 'Karen', 'Mack', 'kmack', 'supersecret4', '1986/07/08');
        insert into user values (5, 'Dianne', 'Klein', 'dklein', 'supersecret5', '1991/09/22');
        insert into user values (6, 'Dawn', 'Tillman', 'dtillman', 'supersecret6', '1979/08/30');
        