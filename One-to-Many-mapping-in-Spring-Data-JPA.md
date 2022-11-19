## Intro
In this page, I will show you how to implement one-to-many mapping (Demo with Customer and Order table) and some simple query for 2 tables.

**Source**

https://github.com/giaule91/spring-boot-demo/tree/main/jpa-one-one
```
git clone https://github.com/giaule91/spring-boot-demo.git
cd jpa-one-one
```

**Reference**

https://openjpa.apache.org/builds/2.4.0/apache-openjpa/docs/jpa_overview_meta_field.html#jpa_overview_meta_mappedby
https://openjpa.apache.org/builds/2.4.0/apache-openjpa/docs/jpa_overview_meta_field.html#jpa_overview_meta_cascade

## What is One-to-One relationship
"one record in a table can be associated with one or more records in another table"

For instance, each customer has one or more order(s) (diagram below)

![image](https://user-images.githubusercontent.com/6938931/202862161-e1f2d951-8a5d-4aa2-8289-5bfa55015c45.png)

## Step 1 - Create 2 Entities mapping with 2 tables independently

Customer
Order

## Step 2 - Create relation field for One-to-Many mapping using foreign key in JPA

### Customer table

```
@OneToMany(mappedBy="customer")
private Set<Order> orders;
```

### Address table

```
@ManyToOne
@JoinColumn(name="customer_id", nullable=false)
private Customer customer;
```

@JoinColumn annotation references the mapped column.

## Step 3 - Quick explanation for Lazy fetch type 
FetchType.LAZY - get related data when needing

## Step 4 - Doing query for testing relation

Query to get all Customers and their Order(s). - examine findAll()

Insert an Order 

Note: We can check query from JPA with below config

`spring.jpa.show-sql=true`

`spring.jpa.properties.hibernate.format_sql=true`
