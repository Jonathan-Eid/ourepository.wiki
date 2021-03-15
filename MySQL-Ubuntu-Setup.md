```
sudo apt update
sudo apt install php-mysql
sudo apt install mysql-server
sudo service mysql start
sudo mysql_secure_installation

sudo mysql

CREATE USER 'jon'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON *.* TO 'jon'@'localhost' WITH GRANT OPTION;
CREATE SCHEMA our;


```