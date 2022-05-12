# Welcome to the UserAccount wiki!

## Pre-step
* Install Mysql
* Create schema 'testdb'
* Modify application.properties in project UserAccount and BlacklistUserAccount
  * spring.datasource.url = jdbc:mysql://localhost:3306/testdb -> to your local pc mysql url
  * spring.datasource.username = admin -> mysql user name
  * spring.datasource.password = admin -> mysql user pass
* Execute script testdb_user.sql and testdb_blacklist_user.sql 
