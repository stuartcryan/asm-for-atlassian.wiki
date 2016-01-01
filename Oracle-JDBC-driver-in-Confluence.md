With the most recent version of Confluence it seems that due to licensing the Oracle JDBC driver has once again been removed from being bundled with the application.

Therefore in version v0.1.6 I have added the ability to handle copying over the JDBC driver for Confluence (and in the next version will expand this to the other applications also for future proofing).

All you will need to do is download the ojdbc6.jar file into a location on your server and then update settings.cfg to add the line:

[general]

dbJDBCJar=/path/to/ojdbc6.jar

When you also have "Oracle" selected as the database type we will now check the Confluence install for existence of ojdbc6.jar and if it does not exist (and you have the above parameter defined) we will copy it over.