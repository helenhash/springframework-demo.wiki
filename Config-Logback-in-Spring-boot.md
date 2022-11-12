We have some Java logging frameworks, but in Spring boot, Logback is default.

"Logback is a logging framework for Java applications, created as a successor to the popular log4j project." -stackify

![image](https://user-images.githubusercontent.com/6938931/201460719-2a222caf-7d20-42af-84ef-b41bf6465583.png)

## Configure Logback dependency

Using spring-boot-starter-logging dependency

Maven (depend on spring boot starter version)

https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-logging/2.7.4

```xml
<dependency>

    <groupId>org.springframework.boot</groupId>

    <artifactId>spring-boot-starter-logging</artifactId>

 </dependency>
```
## Some basic logging config 

I just focus on configuring log in application.properties file instead of logback.xml.

### Log level

![image](https://user-images.githubusercontent.com/6938931/201461681-7977acc2-2cc8-4ee3-8f50-078b3936a852.png)

The appender that was created is then referenced in the root logger

logging level of INFO only messages of level INFO or above (WARN and ERROR) are output to the log. 

```
logging.level.root=info
```

### Log message format for appender

https://www.javatpoint.com/log4j-patternlayout

Example

```
logging.pattern.console=%d{dd-MM-yyyy HH:mm:ss.SSS} %magenta([%thread]) %highlight(%-5level) %logger.%M - %msg%n
```
or we can format with color

```
%clr(%d{yyyy-MM-dd HH:mm:ss.SSS}){yellow}
```


### Class level logging

If you want to log messages of classes at a different level to the root level, then you can define your own logger for the class. 

```
logging.level.com.helen.demo.service.CustomerServiceImpl=debug

logging.level.com.helen.demo.service=debug
```

### Adding logging to one of the springframework packages

We can log message for spring framework package

Ex: org.springframework.boot


### Logging file

```
logging.file=${logging.path}/log.log

logging.pattern.file=%d{dd-MM-yyyy HH:mm:ss.SSS} [%thread] %-5level %logger{36}.%M - %msg%n

```
This one will save all log into single file, but this file will be larger and larger. Therefore, we will use the RollingFileAppender.

RollingFileAppender will save the logs to different files depending on their rolling policy. 

```
logging.file.name=mylog.log
logging.pattern.rolling-file-name=MyApp-%d{yyyy-MM-dd}.%i.log
```
File name format will be

```
mylog.log
mylog-2022-06-29.0.log
mylog-2022-06-28.0.log
```
