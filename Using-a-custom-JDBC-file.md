At this time, custom JDBC files are supported for MySQL databases only. However if you would like to use a custom JDBC file for any of the databases there is a little workaround you can use until a future release where such a feature is enabled.

Firstly set up ASM as though you were going to use the MySQL database (it will download the JDBC connector into the perl directory).

Then open up the settings.cfg file and locate the dbJDBCJar configuration option, change this to the location of your custom JDBC connector and the script will automatically copy this to the application tomcat lib directory when it installs or upgrades.

Note... to ensure you don't end up with conflicts I would recommend you either a) name the file the same as Atlassian does in their directories or b) ensure you delete the Atlassian included JDBC connector form the application directories post install and upgrades.