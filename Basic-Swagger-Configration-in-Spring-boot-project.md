## Why need API documentation ?

https://swagger.io/blog/api-documentation/what-is-api-documentation-and-why-it-matters/

"API documentation is a technical content deliverable, containing instructions about how to effectively use and integrate with an API"

## What is Swagger ?

https://swagger.io/

"Swagger is the standard way of documenting the Standard APIs. Swagger is helpful when deploying APIs in azure. Swagger is primarily used for documenting API"

"Swagger takes the manual work out of API documentation, with a range of solutions for generating, visualizing, and maintaining API docs."

![image](https://user-images.githubusercontent.com/6938931/204818031-271dea2e-61fc-46d3-80bc-28f5ccd2ac09.png)

Swagger UI is a collection of HTML, JavaScript, and CSS assets that dynamically generate beautiful documentation from a Swagger-compliant API.

https://petstore.swagger.io/

## Swagger Structure

https://swagger.io/docs/specification/basic-structure/

Info

basePath

tags

Paths

securityDefinitions

definitions

**Approaches**

Top-down approach: design API before coding

https://swagger.io/tools/swagger-editor/

Bottom-up approach: Documentation From Your API Design

## Swagger with Spring 

1.springfox

2.**springdoc-openapi**

Pre:

Spring boot Project with REST Controller

### Basic Configuration
Automatically generates documentation in JSON/YAML and HTML format APIs. 

```
<dependency>
      <groupId>org.springdoc</groupId>
      <artifactId>springdoc-openapi-ui</artifactId>
      <version>1.6.13</version>
   </dependency>
```

Documentation will be available in HTML format, using the official [swagger-ui jars](https://github.com/swagger-api/swagger-ui.git)

The Swagger UI page will then be available at http://server:port/context-path/swagger-ui.html.

OpenAPI description will be available at the following url for json format: http://server:port/context-path/v3/api-docs

### Custom swagger link

```
# swagger-ui custom path
springdoc.swagger-ui.path=/swagger-ui.html
````

### Springdoc-openapi Properties

https://springdoc.org/#swagger-ui-properties

### Swagger Info Config

```
 @Bean
 public OpenAPI springShopOpenAPI() {
      return new OpenAPI()
              .info(new Info().title("My Test API")
              .description("My Test application")
              .version("v0.0.1")
              .license(new License().name("Apache 2.0").url("http://springdoc.org")))
              .externalDocs(new ExternalDocumentation()
              .description("My Test Documentation")
              .url("..."));
  }
```

https://springdoc.org/index.html#faq



