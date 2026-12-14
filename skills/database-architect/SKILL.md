---
name: database-architect
description: Designs relational database schemas - domain analysis, ER diagram, tables in at least 3NF, inheritance mapping and naming conventions. Use when the user wants to design or build a new relational database, or when a new feature requires schema changes or migrations.
---

# Database Architect

**Rule of thumb**: ALWAYS create the database at least in 3NF (third normal form).  
Use a stricter normal form (BCNF, 4NF, ...) only if the user asks for it.

Work in three steps:

1. Study the domain of interest
2. Draw the Entity-Relationships (ER) diagram
3. Translate the ER diagram into tables

## 1. Study the domain of interest

Before designing anything, read the product document to understand the domain.  
Identify the entities (for example "Order", "Payment", "Task") and the relationships between them.  
Keep iterating until you are sure you have understood and covered all the entities and the relationships.  

### Abstractions

Whenever you identify a concept, ask yourself: within this domain, can the concept be generalized to cover more entity types? If so, model the more generic entity.

Example: you have the "shoe" entity. Ask yourself: Can it be generalized? If the domain also includes (or will include) other kinds of items, add a generic "object" entity and make "shoe" a subtype of it (see the "Inheritance" section for how to implement this). If the domain is a shoes-only e-commerce, there is nothing to generalize: do not add the abstraction.  

## 2. Draw the Entity-Relationships diagram

Once the study is complete, draw the Entity-Relationship (ER) diagram. Requirements:
- Every concept in the domain MUST be represented.
- Every relationships MUST state its type (One-to-One (1:1), One-to-Many (1:N), Many-to-Many (M:N)) and its minimum and maximum cardinality on both sides.

At the end of this step, create an artifact containing the ER diagram, as text or as a diagram, whichever fits the user's request best.

## 3. Translate the ER diagram into tables

Translating the ER diagram into a database is mostly mechanical.

### Entities

Each entity becomes a table.  

### Relationships

- **One-to-One (1:1)**: one of the two tables holds the foreign key (FK) to the other. To choose which one, look at the minimum cardinalities: if participation is optional on one side only, put the FK in the table whose rows always have a counterpart, so the FK column can be NOT NULL. Otherwise, either table works.  
- **One-to-Many (1:N)**: the FK goes in the table on the "many" side, the one whose rows each reference at most one row of the other table.
- **Many-to-Many (M:N)**: create a new table that represents the relationship, with an FK to each of the two entities (see "ER relationship naming" for how to name it).

## Inheritance

When you introduce an abstraction (or the product document already contains one), you need to map inheritance onto relational tables. There are three options.

The examples below use a base entity "object" with a shared attribute name, and a subtype "shoe" with its own attribute size.

### Table-Per-Type (TPT)

Each entity has its own table. The base table holds the shared columns; each subtype table holds only its own columns, and its primary key is also a foreign key to the base table.


| object             |
| ------------------ |
| int object_id (PK) |

| shoe             |
| ------------------ |
| int object_id (PK, FK to object) |
| int size |

**When NOT use it**: when there are, and will be, only a few subtypes (in the example, if the domain is a "shoes ecommerce", there is no need to create abstraction in the first place).

### Table-Per-Hierarchy (TPH)

There is a single table which represents all the inheritance hierarchy, which means several of the columns will probably be sparse. A discriminator column is added which tells the system what type of row this is.

So if you need to create "object" and "shoe" concepts, the tables would be:

| object             |
| ------------------ |
| int object_id (PK) |
| int row_type (0 = "Shoe", other for future implementations of different objects) |
| int size (nullable) |

**When NOT use it**: when the subtypes differ a lot from each other (the table would have many columns and many NULL values).

### Table-Per-Concrete (TPC)

Each entity has its own fully formed table with no references off to any other tables.  
Shared columns are repeated in every table.

| object             |
| ------------------ |
| int object_id (PK) |
| varchar name |

| shoe             |
| ------------------ |
| int shoe_id (PK) |
| varchar name |
| int size |

**When NOT use it**: when the subtypes are very similar and you may need to query all of them together.

## Naming conventions

- Table names are singular (`user`, `order`).
- Primary key columns are named `<table>_id` (`user_id`, `order_id`).
- Foreign key columns are named `<referenced_table>_id` (for example `user_id` in the `order` table).
- Foreign key constraints are named `fk_<referencing_table>_<referenced_table>` (for example `fk_order_user` for `order.user_id` -> `user.user_id`). 
- All other column names are lowercase snake_case (`first_name`, `created_at`).  

### ER Relationships Naming conventions

To name the table derived from a Many-to-Many (M:N) relationship, work out the semantic relationship between the two entities and use the pattern `firsttable_verb_secondtable`.
For example, if users and groups are in an M:N relationship and the meaning is "a user belongs to a group", the name is `user_belong_group`.
If you are not sure about the semantic relationship, fall back to `firsttable_secondtable` (for example `user_group`).
