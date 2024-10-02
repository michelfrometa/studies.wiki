![image](https://github.com/user-attachments/assets/ce8b426c-0655-4ad5-968f-cc3e77779a38)

# Relational databases:

* Faster data updates
* High level of security
* Easy access to data
* Data integrity and accuracy

## [Amazon Aurora](https://aws.amazon.com/rds/aurora/?c=db&sec=srv)
Completely managed, and compatible with MySQL and PostgreSQL. Small or medium size requirements

* Great data availability
* Advanced surveillance, backup, and restoration
* Automatic redundancy
* Fast five times as quickly as a MySQL database
* Fault tolerance works without interruption if one or more components fail
* Capacity for duplication data across three Availability Zones.

## [Amazon RDS](https://aws.amazon.com/rds/?c=db&sec=srv)
Can be managed via a centralized administration panel, a command-line interface, or API calls. Compatible with Amazon Aurora, MySQL, MariaDB, PostgreSQL, Oracle, and Microsoft SQL Server, and may be used similarly. Enterprise-grade applications. [PCI Compliance for Ecomerce](https://www.google.com/search?q=PCI+compliance&sourceid=chrome&ie=UTF-8)

## [Amazon Redshift](https://aws.amazon.com/redshift/?c=db&sec=srv)
Database for extensive data analytics.

# NoSQL or Key-value databases
When does the company need to use the NoSQL database?

* The information is unstructured or semi-structured
* The volume of data is too extensive for a relational database
* The data is a single kind and does not require the controls provided by a relational database
* There is a **demand to manage the enormous amount of unstructured data**, while relational databases are not appropriate for many use cases, especially those seeking very high-speed or dynamic scalability

## [Amazon Dynamo DB](https://aws.amazon.com/dynamodb/?c=db&sec=srv)
can handle Serverless web applications, [AWS Microservices](https://www.techmagic.co/blog/guide-for-aws-microservices/), and mobile backends.

# In-memory databases
Amazon's In-memory database stores all of the data in RAM, making queries quicker by removing the need to access disks.

## [Amazon ElastiCache](https://aws.amazon.com/elasticache/?c=db&sec=srv)
Amazon ElastiCache use cases are:

Online apps and websites operate session storage
Gaming uses leaderboards and discussion rooms
Geospatial services provide real-time mapping and positioning
Real-time analytics report data, including sensor processing the Internet of Things and AI applications

# Document Databases
Stores information using a document-oriented approach. The database engine utilizes this stored data structure to generate metadata needed for database optimization and queries.
## [Amazon DocumentDB](https://aws.amazon.com/documentdb/?c=db&sec=srv)
MongoDB compatible

# Graph databases
The most used graph database use cases are:

Fraud detection
Social networking
Recommendation engines

## [Amazon Neptune](https://aws.amazon.com/neptune/?c=db&sec=srv)
Managed
It seems like a NoSQL database since there are no queries or tables, just vertices and edges
There is also a point-in-time restore, read replicas, and continuous backup.


3 steps to choose the right AWS databases
When deciding on the best database for the work, businesses should estimate what usability they want from the service and select a service based on its functionality.

#1. Evaluate your needs for AWS databases:

Based on access characteristics and/or the pattern of data being stored
Structured, semi-structured, or segregated by size, speed, or scale
Relational, document, graph, in-memory, or search

#2. Choose the use case that you want to cover:

Real-time data analytics
Million of users
Low latency
Transferring administration responsibilities

#3. Discover the technology stack

Cloud architecture (Private clouds, public clouds, hybrid clouds, and multi-clouds)
Application's data structure (Store hierarchical data, like folder structure, organization structure, XML/HTML data)





Source: https://www.linkedin.com/pulse/how-choose-right-aws-database-techmagic/