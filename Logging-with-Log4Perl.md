ASM uses Log4Perl to provide logging in a Log4j style format. The default level of logging is recommended to be set at DEBUG. While this is rather verbose it will help with any issues that may arise and allow bugs to quickly be tracked down.

If you would like to change the level of debugging to create a less verbose log for you to read, you can do so by editing the log4j.conf file. Some examples are provided below:

### Example with debugging off

`############################################################`

`# A simple root logger with a Log::Log4perl::Appender::File`

`# file appender in Perl.`

`############################################################`
 

`log4perl.rootLogger=INFO, LOGFILE`
 

`log4perl.appender.LOGFILE=Log::Log4perl::Appender::File`

`log4perl.appender.LOGFILE.filename=/var/log/atlassianSuiteManager.log`

`log4perl.appender.LOGFILE.mode=append`
 

`log4perl.appender.LOGFILE.layout=PatternLayout`

`log4perl.appender.LOGFILE.layout.ConversionPattern=[%d] (Line %L) %c - %m%n`
 

`log4perl.appender.Screen         = Log::Log4perl::Appender::Screen`

`log4perl.appender.Screen.stderr  = 0`

`log4perl.appender.Screen.layout = Log::Log4perl::Layout::SimpleLayout`


### Example with core error logging only

`############################################################`

`# A simple root logger with a Log::Log4perl::Appender::File`

`# file appender in Perl.`

`############################################################`

 

`log4perl.rootLogger=WARN, LOGFILE, Screen`

 

`log4perl.appender.LOGFILE=Log::Log4perl::Appender::File`

`log4perl.appender.LOGFILE.filename=/var/log/atlassianSuiteManager.log`

`log4perl.appender.LOGFILE.mode=append`

 

`log4perl.appender.LOGFILE.layout=PatternLayout`

`log4perl.appender.LOGFILE.layout.ConversionPattern=[%d] (Line %L) %c - %m%n`

 

`log4perl.appender.Screen         = Log::Log4perl::Appender::Screen`

`log4perl.appender.Screen.stderr  = 0`

`log4perl.appender.Screen.layout = Log::Log4perl::Layout::SimpleLayout`
 