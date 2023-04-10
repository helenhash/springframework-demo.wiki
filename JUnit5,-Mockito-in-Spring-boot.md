## Config

https://www.baeldung.com/mockito-junit-5-extension
https://howtodoinjava.com/spring-boot2/testing/spring-boot-mockito-junit-example/

```
 <!-- exclude junit 4 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
            <exclusions>
                <exclusion>
                    <groupId>junit</groupId>
                    <artifactId>junit</artifactId>
                </exclusion>
            </exclusions>
        </dependency>

        <!-- junit 5 -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-engine</artifactId>
            <version>${junit-jupiter.version}</version>
            <scope>test</scope>
        </dependency>
```
exclude junit4 from spring-boot-starter-test, and include the JUnit 5 jupiter
Mockito is also include in spring boot test starter

Starting with Spring Boot 2.4, JUnit 5’s vintage engine has been removed from spring-boot-starter-test.

```
<dependency>
    <groupId>org.junit.vintage</groupId>
    <artifactId>junit-vintage-engine</artifactId>
    <scope>test</scope>
    <exclusions>
        <exclusion>
            <groupId>org.hamcrest</groupId>
            <artifactId>hamcrest-core</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

## Annotations

### @SpringBootTest 

The @SpringBootTest annotation is useful when we need to bootstrap the entire container.

The @SpringBootTest annotation tells Spring Boot to look for a main configuration class (one with @SpringBootApplication, for instance) and use that to start a Spring application context. 
```
@RunWith(SpringRunner.class)
@SpringBootTest(
  webEnvironment = SpringBootTest.WebEnvironment.MOCK,
  classes = Application.class)
@AutoConfigureMockMvc
@TestPropertySource(
  locations = "classpath:application-integrationtest.properties")
```

### @MockBean

we don't need to know or care about how the persistence layer is implemented. 

bypass the call to the actual Repo




