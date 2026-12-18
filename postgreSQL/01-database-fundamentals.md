# Database Fundamentals

> PostgreSQL Learning Notes --- Lessons 01--02\
> Focus: Database concepts and the foundation of the relational model.

## Learning Goals

After completing these lessons, you should be able to:

-   Explain the difference between a database and a DBMS.
-   Distinguish DBMS, RDBMS, PostgreSQL, and MongoDB.
-   Explain the basic idea behind the relational model.
-   Understand relation, tuple, attribute, and domain.
-   Distinguish an entity, entity type, and an entity instance.
-   Relate these concepts to MongoDB's document model.

------------------------------------------------------------------------

# Lesson 01 --- Database Fundamentals

## 1. What Is Data?

**Data** is a collection of raw facts or values that can be stored,
processed, and interpreted.

Examples:

-   A student's name
-   A course price
-   An email address
-   An enrollment date
-   A payment amount

Data becomes useful when it is organized and interpreted in a meaningful
context.

## 2. What Is a Database?

A **database** is an organized collection of data that can be accessed,
managed, updated, and retrieved.

Imagine an LMS with:

-   10,000 students
-   500 instructors
-   1,000 courses
-   50,000 enrollments
-   Thousands of payment records

Keeping all of this information in application memory is not a reliable
long-term solution. We need a system that can store data persistently
and help applications work with it.

That is why databases exist.

## 3. Database vs. DBMS

These two terms are related, but they do not mean the same thing.

  Term       Meaning
  ---------- -----------------------------------------------------------
  Database   The organized collection of data
  DBMS       The software used to create, manage, and access databases

A useful mental model:

-   **Database:** The data being managed.
-   **DBMS:** The software responsible for managing that data.

Examples:

-   PostgreSQL is a DBMS.
-   MongoDB is a DBMS.
-   A database named `skillbridge` created inside PostgreSQL is a
    database.

PostgreSQL is not itself the data collection. It is the software that
manages databases.

## 4. What Is a DBMS?

A **Database Management System (DBMS)** is software that provides
facilities to:

-   Store and retrieve data.
-   Insert, update, and delete data.
-   Organize data.
-   Control access to data.
-   Help maintain data integrity.
-   Manage concurrent access.
-   Recover data after certain failures.

Different DBMS products may use different data models and storage
approaches.

## 5. What Is an RDBMS?

An **RDBMS (Relational Database Management System)** is a DBMS based on
the relational model.

In the relational model, data is represented through relations. In
practical database work, we commonly interact with these relations as
tables.

Examples:

-   PostgreSQL
-   MySQL
-   Microsoft SQL Server
-   Oracle Database

MongoDB is also a DBMS, but it is primarily a document-oriented database
system rather than an RDBMS.

### DBMS vs. RDBMS

  -----------------------------------------------------------------------
  DBMS                                RDBMS
  ----------------------------------- -----------------------------------
  General term for database           A type of DBMS based on the
  management software                 relational model

  May use different data models       Uses the relational model

  Does not necessarily organize data  Represents data using relations
  into relations                      
  -----------------------------------------------------------------------

**Important:** An RDBMS is a category of DBMS. Every RDBMS is a DBMS,
but not every DBMS is an RDBMS.

## 6. What Is the Relational Model?

The **relational model** is a way of representing and organizing data
using relations.

A relation is commonly visualized as a table containing rows and
columns.

For example, a student relation:

    id name    email
  ---- ------- -------------------
     1 Rafi    rafi@example.com
     2 Hasan   hasan@example.com
     3 Sakib   sakib@example.com

The relational model has a mathematical foundation based on concepts
from set theory and predicate logic.

For now, remember:

-   A relation represents data about a particular subject or
    association.
-   A tuple represents one record in a relation.
-   An attribute represents a property of the relation.
-   A domain defines the permitted values for an attribute.

We will study these concepts in detail in Lesson 02.

## 7. PostgreSQL and MongoDB: A High-Level Comparison

  -----------------------------------------------------------------------
  Topic                   PostgreSQL              MongoDB
  ----------------------- ----------------------- -----------------------
  Primary model           Relational              Document-oriented

  Common data             Tables, rows, columns   Collections and
  representation                                  documents

  Query language          SQL                     MongoDB Query API

  Relationships           Commonly represented    Commonly represented
                          with keys and joins     with references or
                                                  embedded documents

  Schema approach         Defined relational      Flexible document
                          structure; supports     structure, with
                          flexible types such as  optional schema
                          JSONB                   validation
  -----------------------------------------------------------------------

Neither database is universally better. The right choice depends on the
data model, consistency requirements, query patterns, operational needs,
and application architecture.

------------------------------------------------------------------------

# Lesson 02 --- The Relational Model: Core Concepts

## 1. Relation

A **relation** is a mathematical concept from the relational model. It
is a set of tuples that share the same attributes.

A relation is commonly represented as a table.

Example:

**Students**

    id name    email
  ---- ------- -------------------
     1 Rafi    rafi@example.com
     2 Hasan   hasan@example.com

### Important Properties of a Relation

In the pure relational model:

-   A relation is a set of tuples.
-   Duplicate tuples are not allowed in a set.
-   Each attribute has a defined domain.
-   Tuple order is not significant.
-   Attribute order is not significant in the mathematical model.

**Practical SQL distinction:** SQL tables can contain duplicate rows
unless constraints or query operations prevent them. SQL also allows a
query result to be ordered with `ORDER BY`. Therefore, a practical SQL
table is not identical in every respect to a mathematical relation.

## 2. Tuple

A **tuple** is one individual record in a relation.

Example:

    id name   email
  ---- ------ ------------------
     1 Rafi   rafi@example.com

The complete row represents one tuple.

### MongoDB Comparison

A MongoDB document has a similar conceptual role:

``` javascript
{
  id: 1,
  name: "Rafi",
  email: "rafi@example.com"
}
```

A tuple and a document both represent an individual record, but their
underlying data models are different.

## 3. Attribute

An **attribute** is a named property of a relation.

In the `Students` relation, these are attributes:

-   `id`
-   `name`
-   `email`

An attribute is commonly visualized as a column in a table.

### MongoDB Comparison

An attribute is conceptually similar to a field in a MongoDB document.

## 4. Domain

A **domain** is the set of permitted values for an attribute.

Examples:

  Attribute     Example domain
  ------------- ------------------------
  `id`          Positive integers
  `name`        Text values
  `age`         Integers from 0 to 150
  `is_active`   `TRUE` or `FALSE`

If an attribute's domain is defined as integers from 0 to 150:

-   `25` is valid.
-   `0` is valid.
-   `151` is outside the domain.
-   `"Hello"` is not an integer.

### Important PostgreSQL Detail

A PostgreSQL data type does not always enforce every business rule in a
domain.

For example, the `INTEGER` type allows negative values and values
greater than 150. To enforce a range such as 0--150, an additional
constraint is needed.

The important distinction:

-   **Data type:** Defines the general kind of value.
-   **Constraint:** Enforces an additional rule on the data.

## 5. Entity, Entity Type, and Entity Instance

An **entity** is a distinguishable real-world person, object, place,
event, or concept about which we want to store information.

Examples in an LMS:

-   Student
-   Instructor
-   Course
-   Payment
-   Enrollment

An **entity type** describes a category of entities.

An **entity instance** is one specific member of that category.

Example:

  Concept           Example
  ----------------- ----------------------------
  Entity type       Student
  Entity instance   Rafi, a particular student
  Entity type       Course
  Entity instance   The JavaScript course

### Entity vs. Relation

These concepts belong to different levels of thinking:

-   **Entity:** What real-world thing are we describing?
-   **Relation:** How is data represented in the relational model?

For example, `Student` is an entity type. A `Students` relation can
represent information about instances of that entity type.

An entity type and a relation are related during database design, but
they are not the same concept.

## 6. Putting the Concepts Together

Consider this relation:

**Students**

    id name   email
  ---- ------ ------------------
     1 Rafi   rafi@example.com

Interpretation:

  Relational concept   In this example
  -------------------- -----------------------------------------
  Entity type          Student
  Entity instance      The student Rafi
  Relation             `Students`
  Tuple                `(1, "Rafi", "rafi@example.com")`
  Attributes           `id`, `name`, `email`
  Domains              The permitted values for each attribute

------------------------------------------------------------------------

# MongoDB-to-Relational Vocabulary

This table is a learning aid, not a claim that the concepts are
perfectly identical.

  -----------------------------------------------------------------------
  Relational model / SQL  MongoDB concept         Relationship
  ----------------------- ----------------------- -----------------------
  Relation / table        Collection              Both organize records

  Tuple / row             Document                Both represent a record

  Attribute / column      Field                   Both describe a
                                                  property

  Domain                  Field validation rules  Both restrict or
                          / BSON type             describe allowed
                                                  values, but work
                                                  differently

  Database                Database                Similar organizational
                                                  concept

  Primary key             `_id`                   Both identify records
                                                  uniquely, with
                                                  different rules and
                                                  implementation
  -----------------------------------------------------------------------

## Key Takeaways

1.  A database is an organized collection of data.
2.  A DBMS is software that manages databases.
3.  An RDBMS is a DBMS based on the relational model.
4.  PostgreSQL is an RDBMS.
5.  The relational model represents data through relations.
6.  A tuple is an individual record.
7.  An attribute is a property of a relation.
8.  A domain is the set of permitted values for an attribute.
9.  An entity type describes a category; an entity instance is one
    specific member.
10. MongoDB and relational databases have concepts that can be compared,
    but their data models are not identical.

------------------------------------------------------------------------

## Progress

-   [x] Lesson 01 --- Database Fundamentals
-   [x] Lesson 02 --- Relational Model: Core Concepts
-   [ ] Lesson 03 --- Keys and Referential Integrity
-   [ ] Lesson 04 --- Relationships and Cardinality
-   [ ] Lesson 05 --- Database Normalization

**Next file:** `02-keys-and-relationships.md`
