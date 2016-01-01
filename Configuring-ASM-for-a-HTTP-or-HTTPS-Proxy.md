Some users have expressed the need for using a HTTP proxy in order to be able to download files on their servers. Therefore ASM has been set up to enable easy configuration of a HTTP proxy to make things as easy as possible (and negate the need for manually downloading files).

There are two separate configurations you will need to configure to fully set this up.

### Configuring the Wrapper Script
1. In the folder where you have atlassianSuiteManger.sh create a new file (if it does not already exist) called shellScriptIncludes.inc
2. Add the following lines to that file:

`export http_proxy=http://yourdomain.com:port`

`PROXYUSER=stuart`

`PROXYPASS=abc123`

(Note if you do not need authentication, do not add the PROXYUSER or PROXYPASS lines)

The wrapper script is now configured for HTTP Proxies
 

### Configuring the Perl Script
1. Open up your settings.cfg (after you have initially run the script at least once)
2. Under the [general] stanza add the following line 

`For Authenticated proxies use:`

`httpNetworkProxy=http://username:password@hostname:port`
 
`Or for anonymous proxies simply use:`

`http://hostname:port`

The Perl script is now correctly configured to use the proxy.