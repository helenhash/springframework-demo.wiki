## Intro
In this page, I will show you how to implement one-to-one mapping (Demo with Customer and Address table) and some simple query for 2 tables.

**Source**

https://github.com/helenhash/springframework-demo/tree/main/data-jpa-demo
```
git clone https://github.com/giaule91/spring-boot-demo.git
cd jpa-one-one
```

**Reference**

https://openjpa.apache.org/builds/2.4.0/apache-openjpa/docs/jpa_overview_meta_field.html#jpa_overview_meta_onetoone
https://openjpa.apache.org/builds/2.4.0/apache-openjpa/docs/jpa_overview_meta_field.html#jpa_overview_meta_cascade

## What is One-to-One relationship
"one record in a table is associated with one and only one record in another table"

Example: one custome has one address (diagram below)

![image](https://user-images.githubusercontent.com/6938931/200153045-c7519374-4d5b-4ec4-8fad-c3a797ec0b5e.png)

Better way to design one-one relationship (shared primary key - customer_id) - go for this way in _step 2_

![image](https://user-images.githubusercontent.com/6938931/200154234-9772e99e-9036-4cc2-bd9d-3cfe76f2b351.png)

## Step 1 - Create 2 Entities mapping with 2 tables independently

## Step 2 - Create relation field for One-to-One mapping using foreign key in JPA

### Customer table
```
@OneToOne(mappedBy = "[field in Address table]", cascade = CascadeType.ALL)`
@PrimaryKeyJoinColumn
```
### Address table
```
@OneToOne` 
@MapsId
@JoinColumn(name = "[share primary key]")
```

## Step 3 - Quick explanation for Lazy fetch type 
FetchType.LAZY - get related data when needing

## Step 4 - Doing query for testing relation

Query to get all Customers and their Address. - examine findAll()

Insert a new customer and related address 

Note: We can check query from JPA with below config

`spring.jpa.show-sql=true`

`spring.jpa.properties.hibernate.format_sql=true`





