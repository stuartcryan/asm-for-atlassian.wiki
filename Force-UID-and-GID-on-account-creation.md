If you would like to force a specific UID and/or GID for accounts that are created using the ASM script this is possible as of version 0.2.0.

To specify a UID or GID for a particular module add either (or both) of the following to its configuration stanza in settings.cfg:

`osUserGID=1234567`

`osUserUID=123456`
 

For example you may have in your settings.cfg something similar to:

`[confluence]`

`javaMinMemory=512m`

`dataDir=/var/atlassian/application-data/confluence`

`latestInstallDirBackupLocation=/opt/atlassian/confluence_backup_20140430_095220`

`osUser=confluence`

`installedVersion=5.4.4`

`crowdSSO=TRUE`

`javaMaxPermSize=256m`

`serverPort=8000`

`processSearchParameter2=classpath /opt/atlassian/confluence`

`installDir=/opt/atlassian/confluence`

`crowdIntegration=TRUE`

`latestDataDirBackupLocation=/var/atlassian/application-data/confluence_backup_20140430_095220`

`javaParams=-Djavax.net.ssl.trustStore=/opt/security/cacerts`

`appContext=NULL`

`enable=FALSE`

`runAsService=TRUE`

`javaMaxMemory=1024m`

`osUserGID=1234567`

`osUserUID=123456`

`processSearchParameter1=java`

`connectorPort=8090`
 

There is no way to configure this via the script, it has been deliberately left as an optional configuration parameter that can be entered into the settings.cfg file if and when it is required by advanced users.