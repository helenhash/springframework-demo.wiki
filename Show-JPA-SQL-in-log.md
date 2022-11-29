
Sometimes, we need to show generated query in JPA to help us can debug the issues. I will figure out the configuration below.

## Using Log (logback)

https://github.com/giaule91/spring-boot-demo/wiki/Config-Logback-in-Spring-boot

```
logging.level.org.hibernate.SQL=DEBUG
logging.level.org.hibernate.type.descriptor.sql.BasicBinder=TRACE
```
"The TRACE log level captures all the details about the behavior of the application. This log level is used in situations where you need to see what happened in your application or what happened in the third-party libraries used. " 

https://www.section.io/engineering-education/how-to-choose-levels-of-logging

## Spring boot config
```
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

## Demo 