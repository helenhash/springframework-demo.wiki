## Config

For previous Spring boot version,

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

https://www.baeldung.com/mockito-junit-5-extension

For newer Spring boot version, The spring-boot-starter-test dependency transitively imports JUnit 5 and Mockito. So we only need to include this dependency.

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```
![image](https://github.com/helenhash/springframework-demo/assets/6938931/46ee850d-edf9-4d13-80f5-c201c8550571)

https://howtodoinjava.com/spring-boot2/testing/spring-boot-mockito-junit-example/

_Starting with Spring Boot 2.4, JUnit 5’s vintage engine has been removed from spring-boot-starter-test._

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
This annotation is used to load complete application context for end to end integration testing
--> Integration Tests

### @TestConfiguration

It allows us to define additional beans or override existing beans in the Spring application context to add specialized configurations for testing.

Cách này sử dụng @TestConfiguration     * Nó chỉ tạo ra Bean trong Context test này mà thôi     * Tiết kiệm thời gian hơn khi sử dụng @SpringBootTest (vì phải load hết Bean lên mà không dùng đến) 

### @WebMvcTest
Spring Boot hỗ trợ test Controller mà không cần khởi động Tomcat Server bằng annotation @WebMvcTest.

Tất nhiên là nếu không khởi động Server, thì phải có một phương thức khác giả lập, vâng, lại là Mock.

### @ExtendWith

https://www.concretepage.com/spring-5/extendwith-springextension-spring-test

https://junit.org/junit5/docs/current/user-guide/#extensions

https://www.baeldung.com/mockito-junit-5-extension

The purpose of Junit 5 extensions is to extend the behavior of test classes or methods

#### SpringRunner (JUnit4)

Spring Boot đã thiết kế ra lớp SpringRunner, sẽ giúp chúng ta tích hợp Spring + JUnit.

Để test trong Spring, trong mọi class Test chúng ta sẽ thêm @RunWith(SpringRunner.class) lên đầu Class Test đó.

You need this annotation to just enable spring boot features like @Autowire, @MockBean etc.. during junit testing
is used to provide a bridge between Spring Boot test features and JUnit. Whenever we are using any Spring Boot testing features in our JUnit tests, this annotation will be required.

#### SpringExtension

```
@ExtendWith(SpringExtension.class)
@ContextConfiguration(classes = AppConfig.class)
```
@ContextConfiguration loads an ApplicationContext for Spring integration test. 

@MockBean is a Spring test framework annotation and used along with @ExtendWith(SpringExtension.class)

https://stackoverflow.com/questions/61433806/junit-5-with-spring-boot-when-to-use-extendwith-spring-or-mockito

#### @MockBean

we don't need to know or care about how the persistence layer is implemented. 

bypass the call to the actual Repo

```
@MockBean
TodoRepository todoRepository;
```

#### MockitoExtension

#### @Mock 

#### @InjectMocks
@Mock is used to declare/mock the references of the dependent beans, while @InjectMocks is used to mock the bean for which test is being created. Save this answer. 
https://howtodoinjava.com/mockito/mockito-mock-injectmocks/

## Spy && Spy Bean

https://www.baeldung.com/mockito-spy
https://springframework.guru/mockito-mock-vs-spy-in-spring-boot-tests/
