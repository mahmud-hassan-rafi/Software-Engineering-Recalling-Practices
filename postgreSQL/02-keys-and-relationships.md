# Keys and Relationships

> PostgreSQL Learning Notes --- Lessons 03--04\
> Focus: Identifying records, enforcing references, and modeling
> relationships.

## Learning Goals

After completing these lessons, you should be able to:

-   Explain why databases need keys.
-   Distinguish super keys, candidate keys, and primary keys.
-   Understand foreign keys and referential integrity.
-   Explain composite keys.
-   Distinguish one-to-one, one-to-many, and many-to-many relationships.
-   Understand junction tables, cardinality, and optionality.
-   Compare relational relationships with common MongoDB modeling
    patterns.

------------------------------------------------------------------------

# Lesson 03 --- Keys and Referential Integrity

## 1. Why Do We Need Keys?

Imagine an LMS student table:

**Students**

    id name    email
  ---- ------- -------------------
     1 Rafi    rafi@example.com
     2 Hasan   hasan@example.com
     3 Rafi    rafi2@example.com

Two students can have the same name. Therefore, a name alone cannot
reliably identify one specific student.

A database needs a reliable way to identify each row. This is one of the
main purposes of keys.

A **key** is an attribute or a combination of attributes used to
identify rows or establish relationships between relations.

## 2. Super Key

A **super key** is any set of one or more attributes that uniquely
identifies each tuple in a relation.

Assume both `id` and `email` are unique in the `Students` relation.

Examples of super keys:

-   `{id}`
-   `{email}`
-   `{id, name}`
-   `{id, email}`

Why are `{id, name}` and `{id, email}` also super keys?

Because `id` already identifies each row uniquely. Adding more
attributes does not remove that uniqueness.

A super key may contain unnecessary attributes.

## 3. Candidate Key

A **candidate key** is a minimal super key.

Minimal means that no attribute can be removed from the key while
preserving its uniqueness.

Assuming `id` and `email` are each unique:

  Attribute set     Super key?   Candidate key?
  --------------- ------------ ----------------
  `{id}`                   Yes              Yes
  `{email}`                Yes              Yes
  `{id, name}`             Yes               No
  `{id, email}`            Yes               No

`{id, name}` is not minimal because `id` alone is sufficient.

A relation can have more than one candidate key.

## 4. Primary Key

A **primary key** is the candidate key selected as the main identifier
for a relation.

For example:

**Students**

    id name    email
  ---- ------- -------------------
     1 Rafi    rafi@example.com
     2 Hasan   hasan@example.com

If `id` is selected as the primary key:

-   `id` must be unique.
-   `id` cannot be `NULL`.
-   A relation has one primary key constraint.
-   That primary key can consist of one attribute or multiple
    attributes.

The `email` attribute may still be a candidate key if it is unique and
minimal. It can be enforced as an alternate key using a `UNIQUE`
constraint and `NOT NULL`.

### Composite Primary Key

A primary key can consist of multiple attributes. This is called a
**composite primary key**.

For example, in an enrollment relation, the combination
`(student_id, course_id)` may identify each enrollment:

    student_id   course_id
  ------------ -----------
             1         101
             1         102
             2         101

Neither column is necessarily unique on its own, but the pair can be
unique.

## 5. Foreign Key

A **foreign key** is an attribute or a set of attributes in one relation
that references a candidate key---commonly the primary key---of another
relation (or of the same relation).

Example:

**Students**

    id name
  ---- -------
     1 Rafi
     2 Hasan
     3 Sakib

**Enrollments**

     id   student_id course
  ----- ------------ ------------
    101            1 JavaScript
    102            2 React
    103            1 PostgreSQL

Here, `Enrollments.student_id` references `Students.id`.

The `student_id` attribute is a foreign key.

A foreign key helps the database enforce valid references. For example,
an enrollment cannot reference `student_id = 99` if no matching student
exists, unless the relationship is configured in a way that permits a
`NULL` reference or another valid referenced row exists.

### Referential Integrity

**Referential integrity** is the consistency rule that keeps references
between related relations valid.

A foreign key is one of the main mechanisms used to enforce referential
integrity.

When a referenced row is updated or deleted, the foreign key's
referential action determines what happens. Common options include:

-   `RESTRICT` or `NO ACTION`
-   `CASCADE`
-   `SET NULL`
-   `SET DEFAULT`

The correct action depends on the application's data rules.

## 6. Composite Key

A **composite key** is a key made from two or more attributes.

Example:

`(student_id, course_id)`

This pair can identify a student's enrollment in a course.

Composite keys are useful when the identity of a record naturally
depends on a combination of values.

A composite key is not automatically a primary key. It can be a
candidate key, and it may be selected as the primary key.

## 7. MongoDB Comparison

  -----------------------------------------------------------------------
  Relational concept      Common MongoDB          Important distinction
                          comparison              
  ----------------------- ----------------------- -----------------------
  Primary key             `_id`                   MongoDB automatically
                                                  provides a unique `_id`
                                                  index for documents in
                                                  a collection

  Foreign key             A stored reference such A reference is usually
                          as `studentId`          an application-level
                                                  convention; MongoDB
                                                  does not generally
                                                  enforce relational
                                                  foreign-key integrity
                                                  automatically

  Composite key           A compound unique index The exact design
                          or combined identifier  depends on the
                                                  collection and its
                                                  access patterns

  Referential integrity   Application validation  Relational databases
                          and coordinated updates can enforce foreign-key
                                                  constraints directly
  -----------------------------------------------------------------------

MongoDB also supports unique indexes and schema validation. These are
useful integrity tools, but they are not identical to relational foreign
keys.

------------------------------------------------------------------------

# Lesson 04 --- Relationships and Cardinality

## 1. What Is a Relationship?

A **relationship** describes an association between entity types.

In an LMS:

-   A student enrolls in a course.
-   An instructor teaches a course.
-   A user has a profile.

When designing a relational database, we need to understand how many
records on one side can be associated with records on the other side.

This leads to relationship cardinality.

## 2. One-to-One (1:1)

In a one-to-one relationship, each row on one side is associated with at
most one row on the other side, and vice versa.

Example:

-   One user has one profile.
-   One profile belongs to one user.

Conceptual structure:

**Users**

    id name
  ---- ------
     1 Rafi

**UserProfiles**

     id   user_id bio
  ----- --------- ----------------------
    101         1 Full-stack developer

The `UserProfiles.user_id` foreign key references `Users.id`.

To enforce at most one profile per user, `user_id` must also be unique.
If every user must have a profile, additional design choices or
application rules are needed to enforce that requirement.

## 3. One-to-Many (1:N)

In a one-to-many relationship, one row on the first side can be
associated with multiple rows on the second side.

Example:

-   One instructor can create many courses.
-   Each course belongs to one instructor.

**Instructors**

    id name
  ---- ------
     1 Rafi

**Courses**

     id title          instructor_id
  ----- ------------ ---------------
    101 JavaScript                 1
    102 React                      1
    103 PostgreSQL                 1

The foreign key is usually stored on the many side:
`Courses.instructor_id`.

## 4. Many-to-Many (M:N)

In a many-to-many relationship:

-   One row on the first side can be associated with multiple rows on
    the second side.
-   One row on the second side can also be associated with multiple rows
    on the first side.

Example:

-   A student can enroll in many courses.
-   A course can have many students.

A relational database commonly represents this with a **junction
table**, also called an associative or bridge table.

### Students

    id name
  ---- -------
     1 Rafi
     2 Hasan

### Courses

     id title
  ----- ------------
    101 JavaScript
    102 React

### Enrollments --- Junction Table

    student_id   course_id
  ------------ -----------
             1         101
             1         102
             2         101

The junction table stores the relationships between students and
courses.

It can also store attributes that belong to the relationship itself:

-   `enrolled_at`
-   `status`
-   `payment_status`
-   `completion_percentage`

A common design is to use `(student_id, course_id)` as a composite
primary key when a student can enroll in a particular course only once.
If multiple enrollment attempts are meaningful, a separate enrollment ID
and an appropriate uniqueness rule may be more suitable.

## 5. Cardinality

**Cardinality** describes how many instances of one entity type can be
associated with instances of another entity type.

Common relationship patterns:

  Relationship   Meaning
  -------------- --------------
  1:1            One to one
  1:N            One to many
  M:N            Many to many

Cardinality describes the allowed number of related instances. It does
not, by itself, tell us whether participation is optional or mandatory.

## 6. Optionality and Minimum/Maximum Participation

**Optionality** describes whether participation in a relationship is
optional or required.

For example:

-   An instructor may have zero courses.
-   Every course may be required to have exactly one instructor.

This can be expressed as:

-   Instructor → Courses: `0..N`
-   Course → Instructor: `1..1`

Interpretation:

-   `0..N`: zero or many related records.
-   `1..1`: exactly one related record.
-   `0..1`: zero or one related record.
-   `1..N`: one or many related records.

In a relational implementation, `NOT NULL`, `UNIQUE`, foreign keys, and
other constraints help enforce these rules. Some cross-table
participation rules may require additional mechanisms or
application-level logic.

## 7. MongoDB Comparison

MongoDB commonly models relationships in two ways:

### Embedding

Related data is stored inside the same document.

``` javascript
{
  _id: 1,
  name: "Rafi",
  profile: {
    bio: "Full-stack developer"
  }
}
```

Embedding can be useful when related data is usually read together and
has a suitable lifecycle.

### Referencing

A document stores an identifier that points to another document.

``` javascript
{
  _id: 101,
  title: "JavaScript",
  instructorId: 1
}
```

Referencing can be useful when data is shared across documents or has an
independent lifecycle.

Unlike a relational foreign key, a MongoDB reference does not
automatically guarantee that the referenced document exists.

The choice between embedding and referencing depends on access patterns,
update patterns, document growth, and consistency requirements.

------------------------------------------------------------------------

# Key Takeaways

1.  A super key uniquely identifies tuples; it may contain unnecessary
    attributes.
2.  A candidate key is a minimal super key.
3.  A primary key is the candidate key selected as the main identifier.
4.  A primary key cannot contain `NULL` values.
5.  A foreign key references a candidate key in the same or another
    relation.
6.  Referential integrity keeps references valid.
7.  A composite key uses multiple attributes together.
8.  One-to-one, one-to-many, and many-to-many describe relationship
    cardinality.
9.  A junction table is a common relational solution for many-to-many
    relationships.
10. Cardinality and optionality are related but distinct ideas.
11. MongoDB supports embedding and referencing; relational foreign-key
    enforcement is different from an ordinary MongoDB reference.

------------------------------------------------------------------------

## Progress

-   [x] Lesson 01 --- Database Fundamentals
-   [x] Lesson 02 --- Relational Model: Core Concepts
-   [x] Lesson 03 --- Keys and Referential Integrity
-   [x] Lesson 04 --- Relationships and Cardinality
-   [ ] Lesson 05 --- Database Normalization

**Next topic:** Normalization --- 1NF, 2NF, 3NF, functional
dependencies, and database anomalies.
