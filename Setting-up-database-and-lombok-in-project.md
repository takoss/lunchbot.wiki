#### MariaDB
* Download MariaDB
* Install. When installing remember your password well. You can leave it blank as well.
* After installing open HeidiSQL and log in to your server with the credentials you created. <br>
  * Hostname / IP: localhost
  * user: root (unless you changed it)
  * password: the one you created
  * port: 3306
* Now, right click on the topmost element (which is the server itself) in the left-hand side menu. Right click -> Create new -> Database
  * Name: lunchbotDB
  * Collation: utf8_estonian_ci
* Your database is now set up, spring will create tables itself.
* Change spring's application.properties file (under backend/src/main/resources) for spring to be able to connect to the database. 
  * You probably only need to change the password, the rest is quite clear.
    * If you left the password blank, just comment out the line with spring.datasource.password
    * If you didn't leave the password blank, make sure it is not commented out and just put the password like this: `spring.datasource.password = PASSWORD_HERE`

#### Lombok
* Makes it so we don't have to write getters and setters
* Go to intellij settings -> Build, Execution, Deployment -> Compiler -> Annotation Processors, and turn on "Enable annotation processing".
* Next, go to Plugins (under settings as well) -> Browse repositories, search for "Lombok Plugin" and install it.
* Restart intellij.
