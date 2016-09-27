# Welcome to the VagrantMasterNode wiki!

## First step for desmotes deployment is to install and configure the mariadb.

`mysql -u root -p<db_pass>`

### Create Database *desmotes*

`CREATE DATABASE desmotes;`

### Initial table *users*

`CREATE TABLE users (
     id INT NOT NULL AUTO_INCREMENT,
     username VARCHAR(255) NOT NULL,
     password VARCHAR(255) NOT NULL,
     PRIMARY KEY (id)
);`

