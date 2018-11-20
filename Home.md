# Wiki
## Setting up central database
1. Install MySQL (refer [MySQL Documentation](https://dev.mysql.com/doc/refman/8.0/en/installing.html)) or any other flavor of MySQL like MariaDB, Percona Server or [MyRocks](http://myrocks.io/docs/getting-started/). 
2. Create the schema
`CREATE DATABASE test;`
3. Create tables
`CREATE TABLE test(
a int
)`
4. Create user
`GRANT INSERT, UPDATE ON test.* to 'user'@'10.10.%.%' IDENTIFIED BY 'xxxx';`

## Configuration
1. Update the username, password and port of remote DB server
