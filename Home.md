<H1 align="center"> Welcome to the Multi-Element Relationally Interconnected Topology Wiki!</H1>

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lyes-s/multi-element-relationally-interconnected-topology/images/phoenix.png" width="50%">
</p>

Table Of Contents
  * [Introduction](#introduction)
  * [Prerequisites 👽][prerequisites]
    * [The Twelve Factor App Methodology 🔥][12-factor]
    * [The SOLID Design Principles 👨‍🎓][solid]
    * [Spring : Application Events 🎆][Spring-Application-Events]
       * [The Power of Spring Events 🦸🏼‍♂️][Exploring-the-Power-of-Spring-Events]
       * [Custom Spring Events ☃️][Implementing-Custom-Spring-Events]
       * [Async and Filtering Events 🚦][Async-and-Filtering-Events]
       * [Transaction Bound Events 💫][Transaction-Bound-Events]
    * [Apache Kafka ❄️][apache-kafka-building-scalable-applications]
		* [Getting Started 🌞][getting-started-kafka]
		* [Using The Kafka Command Line ⌨️][command-line]
		* [Kafka Partitions and Groups 🧙🏽‍♂️][kafka-partitions-and-groups]
		* [Kafka Scaling Concepts 🛰][Kafka-Scaling-Concepts]
		* [Building a Kafka Cluster ☄️][Building-Kafka-Cluster]
		* [Building Scalable Producers 🥧][Building-Scalable-Producers]
		* [Building Scalable Consumers 🍽][Building-Scalable-Consumers]
		* [Kafka Best Practices 🏆][Kafka-Best-Practices]
    * [MongoDB 🧾][learning-mongo-db]
		* [Getting Started 😈][getting-started]
		* [Documents and Collections 🗎][documents-and-collections]
		* [Querying 🏹][querying]
		* [Indexes ☝️][data-and-schema-modelig]
		* [Server Administration ⚙️][server-administration]
  * [Technology Stack 📚][technology-stack]
  * [Definitions 🫀][definitions]
  * [Network Elements 🌨][network-elements]
  * [Network Graph 🌟][network-graph]	

# Introduction

## Preamble

Research and development includes activities that companies undertake to innovate and introduce new products and services. It is often the first stage in the development process. The goal is typically to take new products and services to market and add to the company's bottom line.[[1]](https://www.investopedia.com/terms/r/randd.asp)

To stay ahead of the curve, organizations have to boost the innovation culture in their Research and development teams to make it stronger. 

How can they achieve this ? [[2]](https://numly.io/blog/what-organizations-must-do-to-create-innovation-culture-and-grow-strong-r-d-teams/)

- Deliver world-class innovation
- Focus on building a strong diversity culture 
- Grow strong cross-functional [ Teams x Domains ]

There are three types of Research and development [[3]](https://www.carboncollective.co/sustainable-investing/research-development-rd)

- Basic Research
- Applied Research
- Development Research

The development research (unlike applied research, which concentrates on preparing products for the market) strives to increase customer productivity by providing solutions to improve the production of goods. The goal is to solve customers' problems by simplifying their tasks. 
This is where I focused my efforts in past 5 years with Ciena's Service Organization. That have been said, the Development Research could easily be swapped to an Applied Research.

## Problematic

Under certain circumstances, the access to organizations labeled 'R&D' requires commonly what we may call 'the merit' and this is regardless the type of research and development, the geographical localization, the citizenship and the age of the candidate etc...

How to earn this 'merit' in order to work with any research and development type through the time and the space ? 

## Solution

> “Merit, however inconsiderable, should be sought for and rewarded. Methods are the master of masters.” ~ [ Charles Maurice de Talleyrand ]

Based on Charles Maurice de Talleyrand quote I have decided to design and implement it. M.E.R.I.T : Multi Element Relationally Interconnected Topology based solution was born ! 

The Multi-Element Relationally Interconnected Topology aims to provide an answer to the following question : 

* How to design an interconnected elements model in the context of the Graph theory domain supported by Microservices architecture (and why not at scale !) ?  

### Modeling

02 main approaches :  

- Relational modeling supported by entity-relation model (entities and relations).
- Graph modeling supported by document model (nodes and edges).

### Microservices

Microservices is an architectural style that structures an application as a collection of services that are

- Independently deployable
- Loosely coupled
- Organized around business capabilities
- Owned by a small team
- Highly maintainable and testable

The microservice architecture enables the rapid, frequent and reliable delivery of large, complex applications. [[4]](https://microservices.io/)

08 microservices are put in place through Docker and Docker-Compose to provide a solution to the problematic : 

* Network-Elements : Developed with Spring Boot as RESTful WebService backed by the PostgreSQL relational database. 
* Network-Graph : Developed with Spring Boot as GraphQL WebService backed by MongoDB NoSQL database.
* API Gateway : Developed with Spring Cloud Gateway on top of Spring WebFlux to enable routing requests, load balancing, resiliency etc...
* User Interface : Developed with Spring Boot and Spring MVC with Thymleaf to send CRUD operations to the APIs via the API Gateway.
* Service Registry and Discovery : Local Consul data center (1 Server + 1 Agent) to register and discover services dynamically by the API Gateway. 
* Caching : Redis Cluster (3 Redis Masters + 3 Redis Slave) to enable Redis-Caching 
* Messaging System : Kafka Cluster (3 brokers, 1 Zookeeper) to enable asynchronous messaging, resiliency and high availability of messages.  
* Schema Registry : Confluent Schema Registry provides a RESTful interface for storing and retrieving Avro schema to prevent ill-formatted data from being published by enforcing a broker-side schema ID check during a write attempt.

For more details, please refer to my GitHub repository : https://github.com/lyes-sefiane/multi-element-relationally-interconnected-topology .

[home]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki
[prerequisites]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Prerequisites-%F0%9F%91%BD
[12-factor]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/The-Twelve-Factor-App-Methodology-%F0%9F%94%A5
[solid]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/The-SOLID-Design-Principles-%F0%9F%91%A8%E2%80%8D%F0%9F%8E%93

[Spring-Application-Events]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Spring-Application-Events-%F0%9F%8E%86
[Exploring-the-Power-of-Spring-Events]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Exploring-the-Power-of-Spring-Events-%F0%9F%A6%B8%F0%9F%8F%BC%E2%80%8D%E2%99%82%EF%B8%8F
[Implementing-Custom-Spring-Events]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Implementing-Custom-Spring-Events-%E2%98%83%EF%B8%8F
[Async-and-Filtering-Events]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Async-and-Filtering-Events-%F0%9F%9A%A6
[Transaction-Bound-Events]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Transaction-Bound-Events-%F0%9F%92%AB

[apache-kafka-building-scalable-applications]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Apache-Kafka-Building-Scalable-Applications-%E2%9D%84%EF%B8%8F
[getting-started-kafka]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Getting-Started-%F0%9F%8C%9E
[command-line]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Using-The-Kafka-Command-Line-%E2%8C%A8%EF%B8%8F
[kafka-partitions-and-groups]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Kafka-Partitions-and-Groups-%F0%9F%A7%99%F0%9F%8F%BD%E2%80%8D%E2%99%82%EF%B8%8F
[Kafka-Scaling-Concepts]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Kafka-Scaling-Concepts-%F0%9F%9B%B0
[Building-Kafka-Cluster]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Building-a-Kafka-Cluster-%E2%98%84%EF%B8%8F
[Building-Scalable-Producers]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Building-Scalable-Producers-%F0%9F%A5%A7
[Building-Scalable-Consumers]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Building-Scalable-Consumers-%F0%9F%8D%BD
[Kafka-Best-Practices]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Kafka-Best-Practices-%F0%9F%8F%86 


[learning-mongo-db]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/MongoDB-%F0%9F%A7%BE
[getting-started]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Getting-Started-%F0%9F%98%88
[documents-and-collections]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Documents-and-Collections-%F0%9F%97%8E
[querying]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Querying-%F0%9F%8F%B9
[data-and-schema-modelig]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Indexes-%E2%98%9D%EF%B8%8F
[server-administration]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Server-Administration-%E2%9A%99%EF%B8%8F 


[technology-stack]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Technology-Stack-%F0%9F%93%9A 
[definitions]: https://github.com/lyes-s/network-device-inventory/wiki/Definitions
[network-elements]: https://github.com/lyes-s/network-device-inventory/wiki/Network-Device-Inventory-Service-%F0%9F%A7%BE
[network-graph]: https://github.com/lyes-s/multi-element-relationally-interconnected-topology/wiki/Network-Graph%F0%9F%8C%9F
