ASM is starting to get command line parameters to access additional functionality. Each of these is documented below along with expected behaviour.

* --enable-eap can be used by app developers to skip version checks and allow installation of EAP versions of Atlassian products. Please note, you can only install or upgrade to these once, following that you will need to uninstall the application and re-install. Atlassian does not support upgrades of EAP versions and ASM follows this logic. You can attempt this but it is likely to break.
 

Service Scripts:

* --disable-kill will stop the automatic killing of Atlassian application services when using the individual service scripts (such as 'service confluence stop'). This is implemented for all the service scripts including Bamboo, Crowd, Confluence, Fisheye, JIRA and Stash.
