https://spring.io/guides/gs/caching/
https://viblo.asia/p/su-dung-redis-lam-cache-de-tang-toc-do-truy-van-GrLZD0dwZk0


## What
"Cached data typically includes multimedia such as images, files, and scripts, which are automatically stored on a device the first time a user opens an application or visits a website."

A cache is a way to store the most used data of your application to increase the performance of your application

Without caching, every time a request is received by the backend, a query is sent to the database system for information, and the returned data is processed to construct a response. This may lead to performance issues as the entire process can be rather costly, especially for queries on larger studies. With caching turned on, query responses can be taken directly from the cache if they have already been constructed. They would only be constructed for the initial query.

### Caching Strategies

Cache Aside


![image](https://github.com/helenhash/springframework-demo/assets/6938931/0662e280-8a3b-4339-9e50-ed70cb59d775)

Write Through

![image](https://github.com/helenhash/springframework-demo/assets/6938931/f214fcad-61e8-4efa-b8bb-2d15525ba07b)

Read Through

Write Through

Write Back

https://docs.redis.com/latest/modules/redisgears/jvm/recipes/write-behind/?fbclid=IwAR3UkPyOslGLf-Kw6G_hA43S40x81iIZfLJen9SngE0cygec2I7FuSsPpJ4

### Type
CDN Caching
Database Caching
In-Memory Caching
Web server Caching

## Caching in Spring

Spring boot provides a Cache Abstraction API that allow us to use different cache providers to cache objects.

how we can practically improve the performance of these calls through smart cache management.

### Lib

```
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>5.3.3</version>
</dependency>
```

Howerver, if we use Spring boot, we just add -starter-cache
```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
    <version>2.4.0</version>
</dependency>
```

### Steps
#### Enable caching

@EnableCaching
Annotation @EnableCaching là bắt buộc, nó sử dụng để spring context có thể tìm được các annotation @Cacheable, @CacheEvict, @CachePut

#### Register CacheManager

```
@Configuration
@EnableCaching
public class CachingConfig {

    @Bean
    public CacheManager cacheManager() {
        SimpleCacheManager cacheManager = new SimpleCacheManager();
        cacheManager.setCaches(Arrays.asList(
          new ConcurrentMapCache("directory"), 
          new ConcurrentMapCache("addresses")));
        return cacheManager;
    }
}
```

### Annotation Using

@Cacheable

@CacheEvict 

@CachePut

@Caching

@CacheConfig


