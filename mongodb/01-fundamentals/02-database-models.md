# Database Models

## 1. What Is a Database Model?

**Definition:**

A Database Model defines how data is logically structured, organized, stored, related, and accessed within a database system.

সহজ ভাষায়, Database Model হলো data সাজিয়ে রাখার একটি পদ্ধতি বা design approach।

একটি application-এর data কীভাবে organize হবে, কোন data-এর সঙ্গে কোন data-এর relationship থাকবে এবং কীভাবে সেগুলো access করা হবে — এসব বিষয় Database Model নির্ধারণ করে।

### Why Do We Need Different Database Models?

সব application-এর data একই ধরনের হয় না।

উদাহরণ:

- Banking application-এ financial transactions এবং relationships গুরুত্বপূর্ণ।
- Social media application-এ users, posts, comments এবং relationships গুরুত্বপূর্ণ।
- E-commerce application-এ products, orders, customers এবং inventory থাকে।
- Real-time analytics application-এ দ্রুত data ingestion এবং aggregation প্রয়োজন হতে পারে।

এই ভিন্ন প্রয়োজনের কারণে বিভিন্ন Database Model তৈরি হয়েছে।

---

## 2. Major Types of Database Models

Database-এর বিভিন্ন model রয়েছে। বহুল ব্যবহৃত কয়েকটি হলো:

1. Hierarchical Database Model
2. Network Database Model
3. Relational Database Model
4. Document Database Model
5. Key-Value Database Model
6. Wide-Column Database Model
7. Graph Database Model

এগুলোকে প্রধানত data কীভাবে organize এবং represent করা হয় তার ভিত্তিতে আলাদা করা যায়।

---

## 3. Hierarchical Database Model

**Definition:**

The Hierarchical Database Model organizes data in a tree-like structure where each child record typically has one parent record.

এখানে data একটি Tree Structure অনুসরণ করে।

একটি Parent-এর অধীনে একাধিক Child থাকতে পারে। তবে প্রতিটি Child সাধারণত একটি Parent-এর অধীনেই থাকে।

### Example

ধর, একটি educational institution-এর data:

```text
University
    |
    |--- Faculty of Science
    |       |
    |       |--- CSE Department
    |       |--- Physics Department
    |
    |--- Faculty of Business
            |
            |--- Accounting Department
            |--- Management Department
```

এখানে:

- University হলো Root।
- Faculty হলো Parent Node।
- Department হলো Child Node।

### Characteristics

- Tree-based structure.
- Parent-child relationship.
- One-to-many relationship সহজে represent করা যায়।
- Data access সাধারণত predefined hierarchy অনুসরণ করে।

### Limitations

- একটি child-এর একাধিক parent থাকা কঠিন।
- Complex relationships represent করা কঠিন।
- Structure পরিবর্তন করা জটিল হতে পারে।

### Use Cases

- Legacy banking systems.
- Organizational hierarchies.
- File systems.

---

## 4. Network Database Model

**Definition:**

The Network Database Model represents data using records connected through links, allowing a record to have multiple parent and child relationships.

Hierarchical Model-এর একটি বড় limitation ছিল — একটি Child সাধারণত একটি Parent-এর অধীনে থাকত।

Network Model এই limitation কমানোর জন্য তৈরি হয়েছিল।

এখানে একটি record একাধিক record-এর সঙ্গে সম্পর্কিত হতে পারে।

### Example

একটি University System:

```text
Student A -------- Course X
    |                 |
    |                 |
    |              Student B
    |
    -------- Course Y
                  |
               Student B
```

এখানে:

- একজন Student একাধিক Course-এ enroll করতে পারে।
- একটি Course-এ একাধিক Student থাকতে পারে।

এটি Many-to-Many Relationship।

### Characteristics

- Supports multiple parent-child relationships.
- Uses links or pointers to connect records.
- Represents complex relationships.
- More flexible than the hierarchical model for interconnected data.

### Limitations

- Complex navigation.
- Database structure can become difficult to maintain.
- Application developers may need to understand the underlying relationship paths.

### Use Cases

- Complex inventory systems.
- Legacy enterprise systems.
- Systems with interconnected records.

---

## 5. Relational Database Model

**Definition:**

The Relational Database Model organizes data into tables consisting of rows and columns, with relationships established through keys.

এটি সবচেয়ে পরিচিত Database Model-গুলোর একটি।

এখানে data বিভিন্ন Table-এ সংরক্ষণ করা হয়।

প্রতিটি Table-এ:

- Row represents a record.
- Column represents an attribute.
- Primary Key uniquely identifies a row.
- Foreign Key establishes relationships between tables.

### Example

ধর, আমাদের একটি Learning Platform আছে।

**Students Table**

| student_id | name  | email             |
| ---------- | ----- | ----------------- |
| 101        | Rafi  | rafi@example.com  |
| 102        | Hasan | hasan@example.com |

**Courses Table**

| course_id | title      |
| --------- | ---------- |
| 501       | MongoDB    |
| 502       | PostgreSQL |

**Enrollments Table**

| enrollment_id | student_id | course_id |
| ------------- | ---------- | --------- |
| 1             | 101        | 501       |
| 2             | 101        | 502       |
| 3             | 102        | 501       |

এখানে `student_id` এবং `course_id` ব্যবহার করে বিভিন্ন Table-এর মধ্যে Relationship তৈরি হয়েছে।

### Characteristics

- Data is organized into tables.
- Supports Primary Keys and Foreign Keys.
- Supports relationships between tables.
- Uses SQL in common relational database systems.
- Supports ACID transactions.

### Advantages

- Structured data management.
- Strong data integrity through constraints.
- Powerful querying through SQL.
- Well-established transaction mechanisms.

### Limitations

- Complex relationships may require multiple JOIN operations.
- Schema changes may require careful migration.
- Highly interconnected or rapidly changing data structures can require additional modeling effort.

### Examples of Relational DBMS

- PostgreSQL
- MySQL
- Microsoft SQL Server
- Oracle Database

---

## 6. Document Database Model

**Definition:**

The Document Database Model stores data as self-contained documents, typically using JSON-like structures.

এবার আসি আমাদের মূল জায়গায় — MongoDB।

Relational Database-এ data Table, Row এবং Column আকারে organize করা হয়।

অন্যদিকে Document Database-এ data Document আকারে সংরক্ষণ করা হয়।

একটি Document-এর মধ্যে বিভিন্ন field এবং nested data থাকতে পারে।

### Example

ধর, আমাদের একটি Student আছে।

```json
{
  "_id": 101,
  "name": "Rafi",
  "email": "rafi@example.com",
  "courses": [
    {
      "courseId": 501,
      "title": "MongoDB"
    },
    {
      "courseId": 502,
      "title": "PostgreSQL"
    }
  ],
  "address": {
    "city": "Dhaka",
    "country": "Bangladesh"
  }
}
```

লক্ষ কর:

- Student-এর basic information একই Document-এ রয়েছে।
- Courses একটি Array-এর মধ্যে রয়েছে।
- Address একটি Embedded Document।
- Nested structure তৈরি করা সম্ভব।

MongoDB এই Document Database Model অনুসরণ করে।

### Characteristics

- Stores data as documents.
- Supports nested objects and arrays.
- Flexible document structure.
- Supports embedded and referenced relationships.
- Uses BSON internally for document storage.
- Supports indexing and aggregation.

### Advantages

- Natural representation of application objects.
- Flexible schema design.
- Related data can be embedded together.
- Suitable for many evolving application data structures.

### Limitations

- Poor schema design can lead to data duplication.
- Large documents can become inefficient.
- Complex relationships may require additional queries or `$lookup`.
- Document size is limited.

**Important:** MongoDB-এর একটি BSON Document-এর maximum size 16 MiB।

### Examples of Document Databases

- MongoDB
- Couchbase

---

## 7. Key-Value Database Model

**Definition:**

A Key-Value Database Model stores data as a collection of key-value pairs, where each key uniquely identifies its associated value.

এটি সবচেয়ে সহজ Database Model-গুলোর একটি।

এখানে প্রতিটি data একটি Key এবং তার corresponding Value দিয়ে identify করা হয়।

### Example

```text
"user:101"  -> "Rafi"
"user:102"  -> "Hasan"
"session:1" -> "abc123xyz"
```

এখানে:

- `user:101` হলো Key।
- `Rafi` হলো Value।

Key ব্যবহার করে সংশ্লিষ্ট Value retrieve করা যায়।

### Characteristics

- Simple key-value structure.
- Fast key-based lookups.
- Often optimized for low-latency access.
- Value can be a string, number, serialized object, or binary data.

### Advantages

- Simple data access pattern.
- High performance for key-based operations.
- Useful for caching and session storage.

### Limitations

- Complex queries are generally limited.
- Relationships between values are not naturally represented.
- Searching by arbitrary fields may require additional mechanisms.

### Examples

- Redis
- Amazon DynamoDB (supports key-value and document data models)

---

## 8. Wide-Column Database Model

**Definition:**

The Wide-Column Database Model organizes data into rows and column families, allowing flexible and distributed storage of large datasets.

এখানে traditional relational table-এর মতো fixed column structure অনুসরণ করা বাধ্যতামূলক নয়।

প্রতিটি row-তে ভিন্ন ভিন্ন columns থাকতে পারে, এবং related columns একটি Column Family-এর অধীনে organize করা হয়।

### Example

```text
Row Key: user:101

Profile:
    name: Rafi
    email: rafi@example.com

Activity:
    lastLogin: 2026-12-24
    totalLogins: 120
```

অন্য একটি Row-তে আরও ভিন্ন columns থাকতে পারে।

### Characteristics

- Designed for distributed data storage.
- Supports large-scale datasets.
- Uses row keys and column families.
- Often optimized for high-volume read/write workloads.

### Advantages

- Horizontal scalability.
- Suitable for distributed workloads.
- Efficient for specific large-scale access patterns.

### Limitations

- Data modeling requires understanding query patterns.
- Complex relational queries are not its primary strength.
- Requires careful partition-key design.

### Examples

- Apache Cassandra
- Apache HBase
- Google Cloud Bigtable

---

## 9. Graph Database Model

**Definition:**

The Graph Database Model represents data as nodes, edges, and properties to efficiently manage highly interconnected data.

এখানে মূল বিষয় হলো Relationships।

একটি Graph Database-এ:

- Node represents an entity.
- Edge represents a relationship.
- Properties describe nodes or edges.

### Example

```text
       Rafi
      /    \
 follows   follows
    /        \
 Hasan ---- Karim
       follows
```

এখানে:

- Rafi, Hasan এবং Karim হলো Nodes।
- Follows হলো Relationship বা Edge।

### Characteristics

- Relationship-focused data model.
- Supports complex connections.
- Efficient graph traversal.
- Relationships can contain properties.

### Advantages

- Natural representation of interconnected data.
- Useful for relationship-heavy queries.
- Avoids repeatedly reconstructing complex relationships through traditional joins.

### Limitations

- Not always ideal for simple tabular workloads.
- Requires graph-specific querying and modeling knowledge.
- Distributed graph traversal can be challenging.

### Use Cases

- Social networks.
- Recommendation systems.
- Fraud detection.
- Knowledge graphs.
- Network analysis.

### Examples

- Neo4j
- Amazon Neptune

---

## 10. Comparison of Database Models

| Model        | Data Structure           | Main Strength                     |
| ------------ | ------------------------ | --------------------------------- |
| Hierarchical | Tree                     | Parent-child hierarchy            |
| Network      | Linked records           | Complex relationships             |
| Relational   | Tables                   | Structured data and relationships |
| Document     | Documents                | Flexible nested data              |
| Key-Value    | Key-value pairs          | Fast key-based access             |
| Wide-Column  | Rows and column families | Distributed large-scale workloads |
| Graph        | Nodes and edges          | Highly interconnected data        |

---

## 11. SQL vs NoSQL

SQL and NoSQL are commonly used terms when discussing database technologies.

### SQL Databases

SQL generally refers to relational database systems that organize data into tables and use Structured Query Language.

Examples:

- PostgreSQL
- MySQL
- Microsoft SQL Server

### NoSQL Databases

NoSQL is a broad category of database systems that use data models beyond the traditional relational table model.

Common NoSQL models include:

- Document
- Key-Value
- Wide-Column
- Graph

Examples:

- MongoDB
- Redis
- Cassandra
- Neo4j

### Important Differences

| SQL / Relational                               | NoSQL                                         |
| ---------------------------------------------- | --------------------------------------------- |
| Typically uses relational tables               | Uses various data models                      |
| Usually uses predefined schemas                | Schema flexibility varies by system           |
| Relationships often use foreign keys and joins | Relationships depend on the database model    |
| SQL is commonly used                           | Query languages and APIs vary                 |
| Strong relational constraints are common       | Consistency and transaction capabilities vary |

**Important:** NoSQL does not mean No Schema or No SQL at all.

MongoDB, for example, supports schema validation and multi-document ACID transactions.

Also, relational databases can support JSON documents, and some NoSQL databases provide SQL-like query languages.

---

## 12. Where Does MongoDB Fit?

MongoDB belongs to the Document Database Model.

It stores data as BSON documents organized into collections.

```text
MongoDB
   |
   |--- Database
          |
          |--- Collection
                 |
                 |--- Document
                 |
                 |--- Document
                 |
                 |--- Document
```

A MongoDB document can contain:

- Fields
- Nested Documents
- Arrays
- Different BSON data types

Example:

```json
{
  "_id": "student-101",
  "name": "Rafi",
  "skills": ["React", "Node.js", "MongoDB"],
  "address": {
    "city": "Dhaka",
    "country": "Bangladesh"
  }
}
```

This structure allows application developers to represent many application objects naturally.

---

## 13. Important Concepts to Remember

1. A Database Model defines how data is organized and represented.
2. Relational databases organize data into tables.
3. Document databases organize data into documents.
4. Key-Value databases organize data using key-value pairs.
5. Graph databases focus on relationships between entities.
6. Wide-Column databases are designed for distributed, large-scale workloads.
7. MongoDB is a Document-Oriented DBMS.
8. NoSQL does not mean that a database has no schema.
9. No single database model is best for every application.

---

## 14. Interview Questions

### Q1. What is a Database Model?

A database model defines how data is structured, organized, stored, and related within a database system.

### Q2. What is the difference between relational and document databases?

Relational databases organize data into tables with rows and columns, whereas document databases store data as documents containing fields, nested objects, and arrays.

### Q3. What type of database is MongoDB?

MongoDB is a document-oriented NoSQL database management system that stores data in BSON documents.

### Q4. What are the major types of NoSQL databases?

The four major categories are Document, Key-Value, Wide-Column, and Graph databases.

### Q5. Does NoSQL mean No Schema?

No. NoSQL databases do not necessarily follow the traditional relational schema model, but many support schema validation and structured data constraints.

### Q6. When would you choose a Graph Database over a Relational Database?

A Graph Database is preferable when the application primarily involves highly interconnected data and requires frequent relationship traversal, such as social networks and fraud detection systems.

### Q7. Is MongoDB schema-less?

MongoDB is schema-flexible rather than strictly schema-less. Documents in a collection can have different structures, but schema validation can enforce specific rules.

---

## 15. Official Documentation

- [MongoDB Manual](https://www.mongodb.com/docs/manual/)
- [MongoDB Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/)
- [MongoDB BSON Types](https://www.mongodb.com/docs/manual/reference/bson-types/)
