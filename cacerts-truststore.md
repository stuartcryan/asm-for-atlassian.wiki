For those of you running the applications over SSL, you will be all too familiar with the need for the java cacerts truststore on Bamboo, Confluence, Crowd, JIRA, Fisheye and Stash. This has been one of the things that has never been copied over between upgrades and had to be manually set up each time.

However ASM now allows you to do this easily. To set up please follow these steps:

1. Create a new directory, I generally choose /opt/atlassian/security
1. Copy your existing cacerts file into this location (if you have a separate file for each application I suggest you rename it to cacerts_bamboo for example)
1. When you configure the application in ASM, add the following line to the JAVA_OPTS setting:
1. -Djavax.net.ssl.trustStore=/opt/atlassian/security/cacerts 
1. Each time you upgrade the application you have configured this for the truststore will be available and loaded for use.