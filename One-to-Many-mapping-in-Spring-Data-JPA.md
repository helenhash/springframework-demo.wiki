## Intro
In this page, I will show you how to implement one-to-many mapping (Demo with Customer and Order table) and some simple query for 2 tables.

**Source**

https://github.com/helenhash/springframework-demo/tree/main/data-jpa-demo
```
git clone https://github.com/giaule91/spring-boot-demo.git
cd jpa-one-one
```

**Reference**

https://openjpa.apache.org/builds/2.4.0/apache-openjpa/docs/jpa_overview_meta_field.html#jpa_overview_meta_mappedby
https://openjpa.apache.org/builds/2.4.0/apache-openjpa/docs/jpa_overview_meta_field.html#jpa_overview_meta_cascade

## What is One-to-Many relationship
"one record in a table can be associated with one or more records in another table"

For instance, each customer has one or more order(s) (diagram below)

![image](https://user-images.githubusercontent.com/6938931/202862223-e18ed295-e96a-41a5-bb46-3c1fb00cbd73.png)

## Step 1 - Create 2 Entities mapping with 2 tables independently

Customer

Order

## Step 2 - Create relation field for One-to-Many mapping using foreign key in JPA

### Customer table

```
@OneToMany(mappedBy="customer")
private Set<Order> orders;
```

### Order table

```
@ManyToOne
@JoinColumn(name="customer_id", nullable=false)
private Customer customer;
```

@JoinColumn annotation references the mapped column.

## Step 3 - Quick explanation for Lazy/Eager fetch type 
FetchType.LAZY - get related data when needing

FetchType.EAGER - fetch fully at the time their parent is fetched

## Step 4 - Doing query for testing relation

Query to get all Customers and their Order(s). - examine findAll()

Insert an Order 

Note: We can check query from JPA with below config

`spring.jpa.show-sql=true`

`spring.jpa.properties.hibernate.format_sql=true`

**Note**

Issue: InvalidDefinitionException: No serializer found for class org.hibernate.proxy.pojo.bytebuddy.ByteBuddyInterceptor 
hibernateLazyInitializer

- Add below property to application.properties file

```
spring.jackson.serialization.fail-on-empty-beans=false
```
- Better solution

Use view object to return to client instead of using entity.


