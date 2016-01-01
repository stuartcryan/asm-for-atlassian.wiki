The full list of currently available features in ASM includes:

* Supports Redhat/CentOS
* Supports Ubuntu/Debian
* Installs, upgrades and uninstalls Bamboo, Crowd, Confluence, Fisheye, JIRA and Stash
* Generate and manage init.d scripts for those applications that need it (now with improved handling of hung processes)
* Generates a suite wide init.d script for easily stopping, starting or restarting your suite (i.e. 'service atlassian stop/start/restart')
* Manages setting up the application as a service within the OS (such as with chkconfig on Redhat)
* Manage the download and installation of the MySQL JDBC driver for installations that require it
* Manage OS users dedicated to each application
* Manages folder permissions and ensures that they are correct
* Manages custom configuration options including:
* Custom Context (such as /wiki for Confluence)
* Custom Ports
* Custom Java startup parameters
* Custom memory configurations (including Xms Xmx and Permgen options)
* Apache reverse proxy configuration for Tomcat and Jetty
* Crowd integration and Crowd SSO config across upgrades
* Binary installers for Confluence and JIRA are now no longer used. This should result in faster upgrades and less downtime.
* Creates passwords for any system (OS) users that are created.
* Downloads new install files before shutting down services (to minimise downtime).
* Detects duplicate port assignments.
* Detects and warns for SELinux.
* Provides option to force UIDs and GIDs for user accounts creation.
* Visually identifies if upgrades to applications are available, also tells you what version you have installed and what version is available.
* Manages custom CATALINA_OPTSas well as JAVA_OPTS
* Takes a backup of the application and data directories before upgrades (now with the option to compress)