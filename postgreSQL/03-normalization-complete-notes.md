# Database Normalization --- Complete Study Notes

> **Purpose:** A long-term, practical notebook for learning relational
> database normalization from fundamentals through advanced normal
> forms.
>
> **Learning language:** Bangla explanations with standard English
> database terminology.
>
> **How to use:** Read one section at a time, explain the idea in your
> own words, solve the validation questions, and only then move forward.
> Add new examples and corrections here as we learn.

---

## 0. The most important rules --- quick revision

### 3NF (Third Normal Form)

For every **non-trivial functional dependency** `X → A`, at least one
condition must hold:

1.  `X` is a **superkey**, OR
2.  `A` is a **prime attribute**.

**Important:** In 3NF, the left-hand side does **not** always have to be
a superkey. A non-superkey determinant is allowed when the
right-hand-side attribute is prime.

### BCNF (Boyce--Codd Normal Form)

For every **non-trivial functional dependency** `X → Y`:

- `X` must be a **superkey**.

There is no prime-attribute exception in BCNF.

### 2NF (Second Normal Form)

A relation must first be in 1NF, and every non-prime attribute must be
fully functionally dependent on every candidate key. In practical terms:
no non-prime attribute may depend on a proper subset of a candidate key.

### The hierarchy

Under the usual relational definitions:

`1NF → 2NF → 3NF → BCNF`

Satisfying a later normal form implies satisfying the earlier ones. The
reverse is not guaranteed.

---

# Part I --- Foundations

## 1. What is database normalization?

Normalization is the process of organizing relational tables and their
relationships to reduce avoidable redundancy and prevent data anomalies.

It is not simply "splitting every large table." A good decomposition
should preserve the meaning of the data and, where possible, important
constraints.

### Why do we normalize?

Suppose we store student, course, and instructor information in one
table:

Student Course Instructor

---

Rahim Database Karim
Sakib Database Karim
Fahim Database Karim

If Karim teaches Database, the same instructor-course fact is repeated
for every student.

This can create:

- **Update anomaly:** Updating Karim's course requires changing
  multiple rows. Missing one row creates inconsistent data.
- **Insertion anomaly:** We may be unable to store an
  instructor-course fact until a student enrolls.
- **Deletion anomaly:** Deleting the last student's row may
  accidentally remove the only stored copy of an instructor-course
  fact.

Normalization helps separate facts that belong to different entities or
relationships.

### Important distinction

- **Redundancy** means the same fact is stored repeatedly.
- **Anomaly** is an undesirable problem caused by the way facts are
  stored or modified.
- Normalization reduces structural redundancy; it does not mean every
  repeated value is automatically wrong. For example, a foreign key
  value may legitimately repeat.

## 2. Relation, tuple, attribute, domain

---

Term Meaning Example

---

Relation A table-like set of `Students`
tuples

Tuple One row/record One student's row

Attribute A column/property `StudentID`

Domain Allowed set/type of Positive integer IDs
values for an attribute

Relation schema Relation name plus its `Students(StudentID, Name)`
attributes

Relation instance The actual rows at a Current student records
particular time

---

A relation is conceptually a set of tuples, so duplicate tuples are not
part of the formal relational model. SQL tables can allow duplicate rows
unless constraints prevent them.

## 3. Entity and relationship

- **Entity:** A distinguishable real-world thing, such as a Student,
  Course, Instructor, or Department.
- **Entity type:** The category or structure describing similar
  entities, such as Student.
- **Relationship:** An association between entities, such as a student
  enrolling in a course.

Example:

- Student entity: `StudentID`, `StudentName`
- Course entity: `CourseID`, `CourseName`
- Enrollment relationship: connects a student with a course and may
  have its own attribute such as `Grade`.

A many-to-many relationship is commonly represented by a
junction/associative table.

## 4. Keys

### Superkey

A set of one or more attributes that uniquely identifies every tuple in
a relation.

A superkey may contain unnecessary attributes.

Example: If `StudentID` uniquely identifies a student, then all of these
are superkeys:

- `{StudentID}`
- `{StudentID, StudentName}`
- `{StudentID, StudentName, Email}`

The latter sets contain extra attributes.

### Candidate key

A **minimal superkey**: it uniquely identifies every tuple, and removing
any attribute makes it stop being a superkey.

Example:

- `{StudentID}` is a candidate key.
- `{StudentID, StudentName}` is not a candidate key if `StudentID`
  alone is enough.

### Primary key

The candidate key selected as the main identifier in a database design.

A relation can have multiple candidate keys but one selected primary key
(in a conventional SQL table design).

### Alternate key

A candidate key that was not selected as the primary key.

### Composite key

A key containing more than one attribute, e.g. `(StudentID, CourseID)`.

### Foreign key

An attribute or attribute set in one relation that references a
candidate/primary key in another relation. It represents and enforces a
relationship.

### Prime and non-prime attributes

- **Prime attribute:** An attribute that belongs to at least one
  candidate key.
- **Non-prime attribute:** An attribute that belongs to no candidate
  key.

Prime does **not** mean "unique by itself." An attribute can be prime
because it is one component of a composite candidate key.

Example:

Candidate keys: - `(StudentID, CourseID)` - `(StudentID, InstructorID)`

Then `StudentID`, `CourseID`, and `InstructorID` are all prime
attributes, even if none is unique alone.

### Key relationships to memorize

- Every candidate key is a superkey.
- Not every superkey is a candidate key.
- A candidate key is a minimal superkey.
- Every attribute in at least one candidate key is prime.
- A primary key is one selected candidate key.

## 5. Functional dependency (FD)

A functional dependency `X → Y` means:

> If two tuples have the same value(s) for X, they must also have the
> same value(s) for Y.

In other words, X functionally determines Y.

Example:

`StudentID → StudentName`

If the business rules guarantee one fixed name per student ID, then the
same StudentID cannot be associated with two different StudentNames.

### FD is about rules, not just current sample rows

A few sample rows cannot prove an FD. The business rules and meaning of
the data determine whether an FD is valid.

For example, if the current sample happens to show every student taking
one course, that does not prove `StudentID → CourseID`. A student may
take many courses.

### Trivial and non-trivial FD

- **Trivial FD:** `Y` is a subset of `X`. Example:
  `(StudentID, CourseID) → CourseID`.
- **Non-trivial FD:** `Y` is not a subset of `X`. Example:
  `StudentID → StudentName`.
- **Completely non-trivial FD:** `X` and `Y` have no attributes in
  common.

Normal-form rules are usually stated for non-trivial FDs.

### Full functional dependency

`Y` is fully functionally dependent on `X` if X determines Y, but no
proper subset of X determines Y.

Example:

`(StudentID, CourseID) → Grade`

If neither `StudentID → Grade` nor `CourseID → Grade` holds, Grade
depends on the whole composite determinant.

### Partial functional dependency

A dependency where a proper subset of a composite candidate key
determines an attribute.

Example:

Candidate key: `(StudentID, CourseID)`

FD:

`StudentID → StudentName`

StudentName depends on only part of the composite key.

**For a 2NF violation, the dependent attribute must be non-prime.** A
partial FD whose RHS is prime does not by itself violate 2NF.

### Transitive dependency

A dependency chain where X determines Y and Y determines Z, so X
indirectly determines Z.

Example:

- `EmployeeID → DepartmentID`
- `DepartmentID → DepartmentName`
- Therefore `EmployeeID → DepartmentName` by transitivity.

The chain alone is not a complete test for 3NF. Use the formal 3NF rule
for the definitive decision.

### Multivalued dependency (MVD)

`X ↠ Y` means that, for a fixed X, the set of Y values is independent of
the remaining attributes in the relation.

MVDs are important for 4NF. They are not the same as ordinary FDs.

### Join dependency (JD)

A join dependency states that a relation can be reconstructed exactly by
joining certain projections of it. Join dependencies are central to 5NF.

## 6. Attribute closure

The closure of an attribute set X, written `X⁺`, is the set of all
attributes that can be functionally determined by X using the given FDs.

### Why calculate closure?

Use it to:

- Test whether X is a superkey.
- Find candidate keys.
- Test whether an FD follows from a set of FDs.
- Support minimal-cover and decomposition work.

### Basic closure algorithm

1.  Start with `X⁺ = X`.
2.  Look at each FD `A → B`.
3.  If A is contained in the current closure, add B.
4.  Repeat until no more attributes can be added.

### Example

Relation: `R(A, B, C, D)`

FDs: - `A → B` - `B → C` - `C → D`

Find `A⁺`:

- Start: `{A}`
- From `A → B`: `{A, B}`
- From `B → C`: `{A, B, C}`
- From `C → D`: `{A, B, C, D}`

So `A⁺ = {A, B, C, D}`. A is a superkey. Since A is a single attribute,
it is also minimal and therefore a candidate key.

### Candidate-key discovery checklist

1.  Identify attributes that never appear on the RHS of any FD. These
    must be included in every candidate key (for the given FD set).
2.  Compute closure of the required attributes.
3.  If closure does not contain all relation attributes, add possible
    attributes and compute again.
4.  Test minimality by removing one attribute at a time.
5.  Check for other minimal combinations; do not assume there is only
    one candidate key.

## 7. Armstrong's axioms

These are sound and complete inference rules for functional
dependencies.

1.  **Reflexivity:** If `Y ⊆ X`, then `X → Y`.
2.  **Augmentation:** If `X → Y`, then `XZ → YZ`.
3.  **Transitivity:** If `X → Y` and `Y → Z`, then `X → Z`.

Common derived rules:

- **Union:** If `X → Y` and `X → Z`, then `X → YZ`.
- **Decomposition:** If `X → YZ`, then `X → Y` and `X → Z`.
- **Pseudotransitivity:** If `X → Y` and `WY → Z`, then `WX → Z`.

## 8. Equivalence and minimal (canonical) cover

Two FD sets F and G are equivalent if they imply exactly the same set of
functional dependencies.

A **minimal cover** (also called canonical cover in many textbooks) is
an equivalent FD set with:

- A single attribute on the RHS of each FD.
- No extraneous attribute on any LHS.
- No redundant FD.

A common process:

1.  Split every RHS into single attributes.
2.  Remove extraneous LHS attributes.
3.  Remove redundant dependencies.
4.  Combine dependencies with the same LHS if a combined presentation is
    useful.

We will practise this after closure and key discovery are comfortable.

---

# Part II --- Normal Forms

## 9. First Normal Form (1NF)

A relation is in 1NF when each attribute value is atomic with respect to
the chosen relational model: each cell holds one value from its domain,
not a list or repeating group.

Bad design:

StudentID Courses

---

10 Database, Networking

Better design:

StudentID Course

---

10 Database
10 Networking

### Remember

- 1NF is about the structure of attribute values and repeating groups.
- "Atomic" depends on the intended domain and operations; it does not
  mean every value must be a single character or cannot contain a
  structured-looking string in every possible model.
- A primary key is needed in practical SQL design to identify rows,
  but 1NF's core definition is about atomic attribute values.

### 1NF validation

Ask: Does a cell contain a list/repeating group where separate values
should be represented as separate tuples or related rows?

## 10. Second Normal Form (2NF)

A relation is in 2NF if:

1.  It is in 1NF.
2.  Every non-prime attribute is fully functionally dependent on every
    candidate key.

Equivalent practical test:

> No non-prime attribute may depend on a proper subset of any candidate
> key.

### Example: 2NF violation

`Enrollment(StudentID, CourseID, StudentName, CourseName, Grade)`

Candidate key: `(StudentID, CourseID)`

FDs: - `StudentID → StudentName` - `CourseID → CourseName` -
`(StudentID, CourseID) → Grade`

StudentName and CourseName are non-prime and depend on only part of the
composite key. This violates 2NF.

Possible decomposition:

- `Students(StudentID, StudentName)`
- `Courses(CourseID, CourseName)`
- `Enrollments(StudentID, CourseID, Grade)`

### Critical warning

Do not say "every partial dependency violates 2NF."

A 2NF violation requires a **non-prime** attribute to be partially
dependent on a candidate key.

If a partial dependency has a prime attribute on the RHS, that alone
does not violate 2NF.

Also check **every candidate key**, not only the primary key.

## 11. Third Normal Form (3NF)

A relation is in 3NF if:

1.  It is in 2NF.
2.  For every non-trivial FD `X → A`, at least one is true:
    - X is a superkey, OR
    - A is a prime attribute.

This is the formal rule. Use it instead of relying only on the phrase
"remove transitive dependency."

### Example: 3NF violation

`Employee(EmployeeID, DepartmentID, DepartmentName)`

FDs: - `EmployeeID → DepartmentID` - `DepartmentID → DepartmentName`

Candidate key: `EmployeeID`

Prime attribute: `EmployeeID`

Non-prime attributes: `DepartmentID`, `DepartmentName`

Check `DepartmentID → DepartmentName`:

- DepartmentID is not a superkey.
- DepartmentName is not prime.

Therefore, it violates 3NF.

A possible decomposition:

- `Employees(EmployeeID, DepartmentID)`
- `Departments(DepartmentID, DepartmentName)`

### Why 3NF allows some non-superkey determinants

Consider:

`Teaching(Student, Course, Instructor)`

FDs: - `(Student, Course) → Instructor` - `Instructor → Course`

Candidate keys: - `(Student, Course)` - `(Student, Instructor)`

All three attributes are prime: - Student appears in both keys. - Course
appears in `(Student, Course)`. - Instructor appears in
`(Student, Instructor)`.

For `Instructor → Course`: - Instructor is not a superkey. - Course is
prime.

So this FD is allowed by 3NF.

This is an important example of a relation that can be in 3NF but not
BCNF.

## 12. Boyce--Codd Normal Form (BCNF)

A relation is in BCNF if, for every non-trivial FD `X → Y` that holds in
the relation:

> X must be a superkey.

There is no prime-attribute exception.

### 3NF vs BCNF

Test 3NF BCNF

---

LHS is a superkey Pass Pass
LHS is not a superkey, RHS is prime Pass Fail
LHS is not a superkey, RHS is non-prime Fail Fail

Therefore: - Every BCNF relation is in 3NF. - A 3NF relation is not
necessarily in BCNF.

### Canonical 3NF-but-not-BCNF example

`Teaching(Student, Course, Instructor)`

FDs: - `(Student, Course) → Instructor` - `Instructor → Course`

Candidate keys: - `(Student, Course)` - `(Student, Instructor)`

All attributes are prime.

For `(Student, Course) → Instructor`: LHS is a candidate key, so it
passes BCNF.

For `Instructor → Course`: Instructor is not a superkey, so it violates
BCNF. It still passes 3NF because Course is prime.

### Why BCNF is useful

3NF may allow certain dependencies with a non-superkey determinant when
the RHS is prime. These can leave some redundancy and anomalies. BCNF
removes this particular allowance by requiring every determinant of a
non-trivial FD to be a superkey.

### BCNF decomposition example

Decompose `Teaching(Student, Course, Instructor)` using
`Instructor → Course`:

- `InstructorCourses(Instructor, Course)`
- `StudentInstructors(Student, Instructor)`

The intersection is `{Instructor}`. Since `Instructor → Course`, the
intersection determines all attributes of `InstructorCourses`; this
makes this binary decomposition lossless under the given FD.

Important trade-off: the original FD `(Student, Course) → Instructor` is
not preserved as a dependency wholly contained in either decomposed
relation. BCNF decomposition can be lossless while failing to preserve
every original FD.

Do not confuse: - **Lossless join:** joining the decomposed relations
reconstructs exactly the original relation, without spurious tuples. -
**Dependency preservation:** the original FDs can be enforced by
checking the decomposed relations individually, without needing to join
them.

BCNF does not guarantee dependency preservation for every decomposition.

## 13. Fourth Normal Form (4NF)

4NF addresses **non-trivial multivalued dependencies (MVDs)**.

A relation is in 4NF if, for every non-trivial MVD `X ↠ Y`, X is a
superkey.

A relation in 4NF must also satisfy the relevant lower normal-form
requirements.

### Intuition

Suppose a teacher independently has: - Multiple skills. - Multiple
languages.

If skills and languages are independent of each other, storing both
lists in one table creates every combination.

Example:

`TeacherInfo(Teacher, Skill, Language)`

Teacher Skill Language

---

Amina SQL Bangla
Amina SQL English
Amina React Bangla
Amina React English

The skills and languages are independent multi-valued facts about Amina.

MVDs: - `Teacher ↠ Skill` - `Teacher ↠ Language`

If Teacher is not a superkey, this violates 4NF.

Decompose into:

- `TeacherSkills(Teacher, Skill)`
- `TeacherLanguages(Teacher, Language)`

### FD vs MVD

- `X → Y`: each X value determines exactly one Y value.
- `X ↠ Y`: for a fixed X, there may be multiple Y values,
  independently of the remaining attributes.

Every FD implies an MVD, but not every MVD is an FD.

## 14. Fifth Normal Form (5NF) / Project-Join Normal Form (PJNF)

5NF deals with non-trivial **join dependencies** that are not implied by
candidate keys.

A relation is in 5NF if every non-trivial join dependency is implied by
its candidate keys.

### Intuition

Sometimes a fact is represented by a relationship among three or more
entity types, and a table can be decomposed into smaller projections
without losing information. But such decompositions must be justified by
the actual business rules.

A common teaching example uses a ternary relation:

`Supply(Supplier, Part, Project)`

Possible decomposition: - `SupplierPart(Supplier, Part)` -
`SupplierProject(Supplier, Project)` - `PartProject(Part, Project)`

This decomposition is valid only if the business rule says the original
triples are exactly reconstructed by joining these pairwise relations.
Do not assume every three-column table can safely be decomposed into
pairs.

5NF is relatively uncommon in everyday application schema design, but it
completes the classic normalization sequence.

## 15. Sixth Normal Form (6NF)

6NF decomposes a relation into irreducible components with respect to
join dependencies.

It is especially relevant to temporal databases and cases where facts
have independent lifetimes or validity periods.

For many ordinary transactional applications, 3NF or BCNF is often the
practical target; 4NF/5NF/6NF are used when their specific dependency
patterns exist.

## 16. Domain-Key Normal Form (DKNF)

A relation is in DKNF when all constraints on the relation are
consequences of domain constraints and key constraints.

It is an ideal form: every business rule would be enforceable through
allowed domains and keys alone.

In real systems, constraints can be more complex than domain and key
constraints, so DKNF is difficult to achieve. It is useful as a
theoretical target rather than a routine design step.

---

# Part III --- Decomposition and Design Quality

## 17. Decomposition

Decomposition means splitting one relation into two or more relations
while preserving the information represented by the original relation.

A decomposition is not automatically good just because the resulting
tables look smaller.

Check at least:

1.  Lossless join.
2.  Dependency preservation.
3.  Whether the resulting relations satisfy the desired normal form.
4.  Whether the schema still represents the business rules correctly.

## 18. Lossless-join decomposition

A decomposition is lossless if joining the decomposed relations
reconstructs exactly the original relation for every legal instance.

It must not create spurious tuples or lose valid tuples.

### Binary decomposition test

For a decomposition of R into R1 and R2, a standard FD-based lossless
test is:

The common attributes `(R1 ∩ R2)` must functionally determine all
attributes of R1 or all attributes of R2 under F⁺.

In symbols, either:

- `(R1 ∩ R2) → R1`, or
- `(R1 ∩ R2) → R2`

must hold.

This test is for a binary decomposition under the given FD set.

### Intuition

The shared columns must be strong enough to match rows correctly, so the
join does not invent combinations.

## 19. Dependency preservation

A decomposition is dependency-preserving if the original FDs can be
enforced by checking constraints on individual decomposed relations,
without joining them back together.

Why it matters: - Easier constraint enforcement. - Less expensive
validation in many cases. - The database can check the relevant rules
locally.

### Lossless vs dependency-preserving

These are different properties.

---

Property Question

---

Lossless Can we reconstruct exactly the
original relation by joining?

Dependency-preserving Can we enforce the original FDs
using the decomposed tables
individually?

---

A decomposition can be lossless but not dependency-preserving.

## 20. 3NF synthesis and BCNF decomposition

### 3NF synthesis (high-level)

A standard 3NF synthesis algorithm:

1.  Find a minimal cover of the FD set.
2.  For each FD (or grouped same-LHS FDs), create a relation containing
    the determinant and dependent attributes.
3.  Remove relations contained in other relations where appropriate.
4.  Ensure at least one relation contains a candidate key of the
    original relation; add one if necessary.

The standard synthesis algorithm can produce a lossless,
dependency-preserving 3NF decomposition.

### BCNF decomposition (high-level)

1.  Find an FD `X → Y` that violates BCNF (X is not a superkey).
2.  Decompose R into:
    - `R1 = X ∪ Y`
    - `R2 = R − (Y − X)`
3.  Repeat on any resulting relation that still violates BCNF.

A standard BCNF decomposition is lossless, but may not preserve all
dependencies.

## 21. Denormalization

Denormalization intentionally introduces controlled redundancy or
combines data to improve read performance or simplify particular
queries.

Examples: - Cached aggregate values. - A reporting table with repeated
descriptive values. - Materialized views. - Carefully maintained read
models.

Denormalization should be deliberate: - Measure the performance problem
first. - Define which source is authoritative. - Decide how updates keep
duplicated data synchronized. - Document consistency and refresh rules.

Normalization is a logical design tool; denormalization is a deliberate
engineering trade-off.

---

# Part IV --- Practical SQL and Application Design

## 22. Mapping normalized relations to SQL tables

A normalized design commonly maps to: - One table per entity. - Junction
tables for many-to-many relationships. - Foreign keys for
relationships. - Unique constraints for candidate keys not selected as
primary keys. - `NOT NULL`, `CHECK`, and other constraints for
domain/business rules where appropriate.

Example:

```sql
CREATE TABLE students (
  student_id BIGINT PRIMARY KEY,
  student_name TEXT NOT NULL
);

CREATE TABLE courses (
  course_id BIGINT PRIMARY KEY,
  course_name TEXT NOT NULL
);

CREATE TABLE enrollments (
  student_id BIGINT NOT NULL REFERENCES students(student_id),
  course_id BIGINT NOT NULL REFERENCES courses(course_id),
  grade TEXT,
  PRIMARY KEY (student_id, course_id)
);
```

The composite primary key enforces one enrollment per student-course
pair.

## 23. Normalization and application performance

Normalization does not mean "always create as many tables as possible."

A normalized design can require joins. Modern relational databases are
designed to execute joins efficiently, but real workload, indexes, data
volume, and query plans matter.

Use normalization to model facts and integrity first. Consider
denormalization only when there is a measured reason and a reliable
consistency strategy.

---

# Part V --- A Repeatable Normalization Workflow

## 24. How to solve a normalization problem

Use this sequence every time:

1.  **Understand the business rules.** Do not infer FDs from sample rows
    alone.
2.  **List all attributes** in the original relation.
3.  **Write the FDs** that follow from the business rules.
4.  **Find candidate keys** using attribute closure and minimality.
5.  **Mark prime and non-prime attributes.**
6.  **Check 1NF.**
7.  **Check 2NF** against every candidate key.
8.  **Check 3NF** using the formal rule: LHS superkey OR RHS prime.
9.  **Check BCNF**: every non-trivial FD must have a superkey on the
    LHS.
10. **Check MVDs and 4NF** if independent multi-valued facts exist.
11. **Check join dependencies and 5NF** when relevant.
12. **Decompose carefully.**
13. **Verify lossless join.**
14. **Verify dependency preservation.**
15. **Translate the design into SQL constraints and tables.**

## 25. Common mistakes to avoid

- Thinking every FD's LHS must be a superkey for 3NF. That is the BCNF
  rule; 3NF has the prime-RHS exception.
- Thinking 3NF and BCNF are identical.
- Thinking every partial FD violates 2NF. The dependent attribute must
  be non-prime.
- Checking only the primary key instead of every candidate key.
- Assuming an attribute is prime just because it looks important or
  unique in sample data.
- Assuming a current sample proves an FD.
- Confusing a superkey with a candidate key.
- Confusing a partial dependency with a non-functional dependency.
- Calling every transitive chain a 3NF violation without applying the
  formal rule.
- Assuming every decomposition is lossless.
- Assuming lossless join automatically means dependency preservation.
- Assuming BCNF always preserves every FD.
- Splitting tables without writing down the business rules first.

---

# Part VI --- Learning and Validation Tracker

Use this checklist to track mastery. Do not mark a topic complete until
you can explain it and solve a fresh example without looking.

- [x] Relation, tuple, attribute, domain, entity, relationship
- [x] Superkey, candidate key, primary key, foreign key
- [x] Prime and non-prime attributes
- [x] Functional dependency
- [x] Trivial and non-trivial FD
- [x] Full and partial functional dependency
- [x] Transitive dependency
- [ ] Attribute closure
- [ ] Candidate-key discovery
- [ ] Armstrong's axioms
- [ ] Minimal/canonical cover
- [x] 1NF
- [x] 2NF
- [x] 3NF
- [x] BCNF
- [ ] Lossless decomposition
- [ ] Dependency preservation
- [ ] 3NF synthesis
- [ ] BCNF decomposition
- [ ] Multivalued dependency
- [ ] 4NF
- [ ] Join dependency
- [ ] 5NF / PJNF
- [ ] 6NF
- [ ] DKNF
- [ ] Denormalization and practical trade-offs
- [ ] Mapping normalized design to PostgreSQL
