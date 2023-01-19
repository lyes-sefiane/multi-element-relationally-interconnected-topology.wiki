**Table Of Contents**
* [Spring Cloud](#spring-cloud)
* [Spring Boot](#spring-boot)
* [Spring Data](#spring-data)
* [Spring for Apache Kafka](#spring-for-apache-kafka)
* [Spring HATEOAS](#spring-hateoas)
* [Hibernate](#hibernate)
* [Redis](#redis)
* [PostgreSQL](#postgresql)
* [MongoDB](#mongodb)
* [Oracle SQL Developer Data Modeler](#oracle-sql-developer-data-modeler)
* [Apache Kafka](#apache-kafka)
* [HashiCorp Consul](#hashicorp-consul)
* [Flyway](#flyway)
* [JUnit 5](#junit-5)
* [Mockito](#mockito)
* [Docker](#docker)
* [Docker Compose](#docker-compose)

# Spring Cloud

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/publisher-subscriber-microservices/images/Spring%20Cloud.png" width="20%"/>
</p>

"Spring Cloud allows developers to implement things such as distributed configuration, service registration, load balancing, the circuit breaker pattern, and more. It provides these tools to implement many common patterns in distributed systems." [[1]](https://spring.io/projects/spring-cloud)

## Spring Cloud Gateway

"Spring Cloud Gateway provides a library for building API gateways on top of Spring and Java. It provides a flexible way of routing requests based on a number of criteria, as well as focuses on cross-cutting concerns such as security, resiliency, and monitoring." [[2]](https://tanzu.vmware.com/developer/guides/spring/scg-what-is/) [[3]](https://spring.io/projects/spring-cloud-gateway)

## Spring Cloud Consul

"Spring Cloud Consul provides Consul integrations for Spring Boot apps through autoconfiguration and binding to the Spring Environment and other Spring programming model idioms. With a few simple annotations you can quickly enable and configure the common patterns inside your application and build large distributed systems with Hashicorp’s Consul." [[4]](https://spring.io/projects/spring-cloud-consul)


# Spring Boot
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/publisher-subscriber-microservices/images/Spring Boot.png" width="30%"/>
</p>

"_Java Spring Framework (Spring Framework) is a popular, open source, enterprise-level framework for creating standalone, production-grade applications that run on the Java Virtual Machine (JVM)._

_Java Spring Boot (Spring Boot) is a tool that makes developing web application and microservices with Spring Framework faster and easier through three core capabilities:_
```
1. Autoconfiguration

2. An opinionated approach to configuration

3. The ability to create standalone applications
```
_These features work together to provide you with a tool that allows you to set up a Spring-based application with minimal configuration and setup._" [[5]](https://www.ibm.com/cloud/learn/java-spring-boot) [[6]](https://spring.io/projects/spring-boot).

# Spring Data

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/Spring Data JPA.png" width="10%"/>
</p>

"_Spring Data’s mission is to provide a familiar and consistent, Spring-based programming model for data access while still retaining the special traits of the underlying data store._"

"_It makes it easy to use data access technologies, relational and non-relational databases, map-reduce frameworks, and cloud-based data services. This is an umbrella project which contains many subprojects that are specific to a given database. The projects are developed by working together with many of the companies and developers that are behind these exciting technologies._" [[7]](https://spring.io/projects/spring-data)


## Spring Data Redis

"_Spring Data Redis, part of the larger Spring Data family, provides easy configuration and access to Redis from Spring applications. It offers both low-level and high-level abstractions for interacting with the store, freeing the user from infrastructural concerns._" [[8]](https://spring.io/projects/spring-data-redis)

## Spring Data MongoDB

"_Spring Data for [MongoDB](https://www.mongodb.org/) is part of the umbrella Spring Data project which aims to provide a familiar and consistent Spring-based programming model for new datastores while retaining store-specific features and capabilities._" [[9]](https://spring.io/projects/spring-data-mongodb)

## Spring Data JPA

_"Spring Data JPA, part of the larger Spring Data family, makes it easy to easily implement JPA based repositories. This module deals with enhanced support for JPA based data access layers. It makes it easier to build Spring-powered applications that use data access technologies."_ [[10]](https://spring.io/projects/spring-data-jpa#overview)

# Spring for Apache Kafka

"_The Spring for Apache Kafka (spring-kafka) project applies core Spring concepts to the development of Kafka-based messaging solutions. It provides a "template" as a high-level abstraction for sending messages. It also provides support for Message-driven POJOs with @KafkaListener annotations and a "listener container". These libraries promote the use of dependency injection and declarative. In all of these cases, you will see similarities to the JMS support in the Spring Framework and RabbitMQ support in Spring AMQP._" [[11]](https://spring.io/projects/spring-kafka)


# Spring HATEOAS

"_Spring HATEOAS provides some APIs to ease creating REST representations that follow the HATEOAS principle when working with Spring and especially Spring MVC. The core problem it tries to address is link creation and representation assembly._" [[12]](https://spring.io/projects/spring-hateoas)

# Hibernate
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/hibernate.png" width="20%"/>
</p>

_"Hibernate ORM enables developers to more easily write applications whose data outlives the application process. As an Object/Relational Mapping (ORM) framework, Hibernate is concerned with data persistence as it applies to relational databases"_ [[4]](https://hibernate.org/)

_"In addition to its own "native" API, Hibernate is also an implementation of the Java Persistence API (JPA) specification. As such, it can be easily used in any environment supporting JPA including Java SE applications, Java EE application servers, Enterprise OSGi containers, etc."_ [[4]](https://hibernate.org/)

# Redis

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/multi-element-relationally-interconnected-topology/images/redis.png" width="45%"/>
</p>

"_Redis is an open source (BSD licensed), in-memory data structure store used as a database, cache, message broker, and streaming engine. Redis provides [data structures](https://redis.io/docs/data-types/) such as [strings](https://redis.io/docs/data-types/strings/), [hashes](https://redis.io/docs/data-types/hashes/), [lists](https://redis.io/docs/data-types/lists/), [sets](https://redis.io/docs/data-types/lists/), [sorted sets](https://redis.io/docs/data-types/sorted-sets/) with range queries, [bitmaps](https://redis.io/docs/data-types/bitmaps/), [hyperloglogs](https://redis.io/docs/data-types/hyperloglogs/), [geospatial indexes](https://redis.io/docs/data-types/geospatial/), and [streams](https://redis.io/docs/data-types/streams/). Redis has built-in [replication](https://redis.io/topics/replication), [Lua scripting](https://redis.io/commands/eval), [LRU eviction](https://redis.io/docs/reference/eviction/), [transactions](https://redis.io/topics/transactions), and different levels of [on-disk persistence](https://redis.io/topics/persistence), and provides high availability via [Redis Sentinel](https://redis.io/topics/sentinel) and automatic partitioning with [Redis Cluster](https://redis.io/topics/cluster-tutorial)._" [[13]](https://redis.io/docs/about/)

# PostgreSQL
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/postgreSQL.png" width="50%"/>
</p>

PostgreSQL[[14]](https://hub.docker.com/r/ubuntu/postgres) [[15]](https://hub.docker.com/r/ubuntu/postgres) is a powerful, open source object-relational database system. It is fully ACID compliant, has full support for foreign keys, joins, views, triggers, and stored procedures (in multiple languages). It includes most SQL:2008 data types, including INTEGER, NUMERIC, BOOLEAN, CHAR, VARCHAR, DATE, INTERVAL, and TIMESTAMP. It also supports storage of binary large objects, including pictures, sounds, or video. It has native programming interfaces for C, C++, Java, .Net, Perl, Python, Ruby, Tcl, ODBC, among others, and exceptional documentation.

# MongoDB

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/multi-element-relationally-interconnected-topology/images/mongodb.png" width="20%"/>
</p>

"_MongoDB is a source-available cross-platform document-oriented database program. Classified as a NoSQL database program, MongoDB uses JSON-like documents with optional schemas._" [[16]](https://www.mongodb.com/)


# Oracle SQL Developer Data Modeler
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/oracle-sql-developer-data-modeler.png" width="15%"/>
</p>

_"Oracle SQL Developer Data Modeler is a free graphical tool that enhances productivity and simplifies data modeling tasks. Using Oracle SQL Developer Data Modeler users can create, browse and edit, logical, relational, physical, multi-dimensional, and data type models. The Data Modeler provides forward and reverse engineering capabilities and supports collaborative development through integrated source code control. The Data Modeler can be used in both traditional and in Cloud environments"_ [[17]](https://www.oracle.com/database/technologies/appdev/datamodeler.html)

# Apache Kafka 
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/multi-element-relationally-interconnected-topology/images/apache-kafka.png" width="50%"/>
</p>

"_Apache Kafka is an open-source distributed event streaming platform used by thousands of companies for high-performance data pipelines, streaming analytics, data integration, and mission-critical applications._" [[18]](https://kafka.apache.org/)

# HashiCorp Consul

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/publisher-subscriber-microservices/images/hashicorp-consul.png" width="50%"/>
</p>

"Consul is a service mesh solution providing a full featured control plane with service discovery, configuration, and segmentation functionality. Each of these features can be used individually as needed, or they can be used together to build a full service mesh." [[19]](https://www.consul.io/docs/intro)

# Flyway
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/Flyway.png" width="25%"/>
</p>

_"Flyway is an open-source database migration tool. It strongly favors simplicity and convention over configuration."_ [[20]](https://flywaydb.org/documentation/)

# JUnit 5
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images/junit-5.png" width="25%"/>
</p>

_"JUnit 5 is the next generation of JUnit. The goal is to create an up-to-date foundation for developer-side testing on the JVM. This includes focusing on Java 8 and above, as well as enabling many different styles of testing."_ [[21]](https://junit.org/junit5/)

# Mockito
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/network-device-inventory/images//mockito.png" width="40%"/>
</p>

_"Mockito is a mocking framework that tastes really good. It lets you write beautiful tests with a clean & simple API. Mockito doesn’t give you hangover because the tests are very readable and they produce clean verification errors."_ [[22]](https://site.mockito.org/)

# Docker
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/publisher-subscriber-microservices/images/docker.png" width="25%"/>
</p>

"_Docker is an open source containerization platform. It enables developers to package applications into containers standardized executable components combining application source code with the operating system (OS) libraries and dependencies required to run that code in any environment._" [[23]](https://www.ibm.com/cloud/learn/docker) 


# Docker Compose
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/publisher-subscriber-microservices/images/docker-compose.png" width="40%"/>
</p>

"_Compose is a tool for defining and running multi-container Docker applications. With Compose, you use a YAML file to configure your application’s services. Then, with a single command, you create and start all the services from your configuration._" [[24]](https://docs.docker.com/compose/) 
