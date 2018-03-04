* Download and install MariaDB.
  * Homebrew: `brew install mariadb`
* Set and remember your password. You may also leave it blank.

### Login using HeidiSQL
* After installing, open HeidiSQL and log in to your server.
  * Hostname: localhost
  * User: root
  * Password: your_password
  * Port: 3306
* Select your server in the left-hand side menu. Right click and choose **Create new > Database**.
  * Name: lunchbotDB
  * Collation: utf8_estonian_ci

### Login using command line
* Alternatively, you can start and log into the server using the command line.
  * `$ mysql.server start`
  * `$ mysql --host=localhost --port=3306 -u root -p`
* Once logged in, create a new database.
  * `MariaDB [(none)]> CREATE DATABASE lunchbotDB COLLATE="utf8_estonian_ci";`

***

* Your database is now set up and Spring will create tables automatically.

* Update the Spring `application.properties` file with database hostname and credentials.
  * If you left the password blank, just comment out the line starting with: `spring.datasource.password`
  * If you did not leave the password blank, make sure it is not commented out: `spring.datasource.password = your_password`