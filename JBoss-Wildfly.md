# Installing Jboss/Wildfly server
Wildfly is a JBoss server distribution
* Download Wildfly from [http://wildfly.org/downloads](http://wildfly.org/downloads)
* Uncompress the archive to a path that we will call JBOSS_HOME

## Configuration
Create the environment variable JBOSS_HOME containing path to the uncompressed folder.

Default server's configuration is stored in *JBOSS_HOME/standalone/configuration/standalone.xml*

## Starting
* Run the *JBOSS_HOME/bin/standalone.bat* (Windows) or *JBOSS_HOME/bin/standalone.sh* (UNIX)
* With default configuration, go to http://localhost:8080/ to check the server is running

## Bonus
### Administration console
* Use *JBOSS_HOME/bin/add-user* to add a *Management User*
* Go to http://localhost:9990/ and use the credentials for the user you've just created