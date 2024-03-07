The testing off application programs has been considered to be part of the software engineering rather than database design.

The traditional approach is to concentrate in the database structures and constraints during conceptual database design.

Modeling concepts of the ER model. Basic data-structuring concepts and constraints of the ER model. Also tge diagrammatic notation associated with the ER model, known as **ER diagrams**.

[Object Modeling Methofologies]

The class diagrams are similar in many ways to the ER diagrams.
UML also specifies operations on objects, which can be used to specify the functional requirements during database design. 

Steps of the Database design process:
1. Requrements collections and analysis. Detailed set of user requrements.
2. Functional requirements. Operations (or transactions) that will be applied by the DB. (Sofware engeneering techniques: data flow diagram, sequence diagram, scenarios)
3. Create a conceptual schema for the DB (Conceptual design). Concise description of the data requirements; includes descriptions of entity types, relationships and constraints. (High level. No technicalities)
4. At this point you can start working on specifying the high level user queries and operations identfied during functional analysis. This also servers as a test for the conceptial schema. It is in this step that modifications to the conceptual schema can be introduced.
5. Now we start implementing the database itself. Logical design or data model mapping: the conceptual schema is transformed from the high-level data model into the implementation data model.
6. Last step is the physical design phase, storage structures, file organizations, indexes, access paths and physical design paraneters.

## 7.3 Entity Types, entity sets, attributes and keys.
### Entities and attributes
An Entity could represent a physical object or a concept.
Each entity has a particular set of attributes.
* Composite versus Simple (atomic) attributes: Composite attributes are a set of simple attributes. Composite attributes are better in cases were the users may refer to some data as a set on a regular basis, but maybe sometimes it is useful to be able to access some of the simple attributes to modify them or just to use them in a different query.
* Single-valued versus multivalued attributes
* Stored versus derived attributes
* Null values: At the beginning Null meant "not applicable" now it is mainly used when the value of a certain attribute is "unknown". It can be known that a value is required, but we don't know the value right now; example: height. I could also be a case that we don't know if there's actually a valid value for that attribute; example: phone number.
* Complex attributes: In general multivalued and composite attributes are can be nested arbitrairly. In order to represent arbitrary nesting, parentheses () are used to group components of a composite attribute, the components are separated by commas. Also braces {} are used to display multivalued attributes.

### Entity types, entity sets, keys and value sets

* Entity Type: Defines a collection (or set) of entities that have the same attributes.
* Entity Set (extension): Collection of all entities of a particular entity type in the database. Usually it has the same name of the enty types that it contains.

![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/8c1adda4-6067-4bb4-948a-f71605913571)

![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/ab4cd80d-a846-4295-b69d-fd251ee50246)

* Key attributes of an entity type: An entity type has one or more attributes whose values are distinct for each individual entity in the entity set.
There can be simple attributes used as key attributes but there are cases were we can generate a key out of other attributes of an entity. In these cases, we use the representation of a composite attribute, but the composite has to be minimal, that is, it only contains the component attributes that are necessary for the key to be created, superfluous attributes must not be included in a key.Key attributes are underlined inside the oval.
An entity type with no key is called a weak entity type.

### Value sets of an attribute: Is the domain of each attribute. Not tipically specified in ER diagrams. Commonly are basic data types (int, str, bool, float) also including date, time and other types specific for databases.

![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/db4a54f6-59df-4909-a16a-4d26c41b7322)

* For single-valued attributes A(e) is restricted to being a singleton.

![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/935376a9-81ca-49fb-8cdb-45d77162d554)

¿What is a cartesian product?

These values represent the data from the current state of the miniworld.

### Multivalued composite attributes
![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/e4d5961d-80a0-42e8-8d6e-c68167352c94)

## 7.4 Relationship types, relationship sets, roles and structural constraints

### 7.4.1 Relationship Types, sets and instances
Relationship type: just an identifier. **R** for exapmple.
Relationship set: An specific association (R, for example) that exists between n entity types

Both concepts are usually refered by the same name. A certain relationship type and its corresponding set will be reffered to with the same name. For example R represents its own type and set of relationships. 

An entity set relates to an other set with relationship sets.
A relationship set **can also be defined** as the **cathesian product** of the entity sets that it associates.

_Each such relationship instance r_i represents the fat that the entities participating are related in some way in the corresponding miniworld situation._

![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/f63e341d-fcda-462b-9b84-47bf1aa7ab3a)


### 7.4.2 Relationship Degree, Role names and recursive relationships

* Degree of a relationship type: Number of participating entity types. (deg2: binary, deg3: ternary)

_An example of a ternary relationship is SUPPLY, shown in Figure 7.10,
where each relationship instance ri associates three entities—a supplier s, a part p,
and a project j—whenever s supplies part p to project j._

![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/7145d511-75fa-49f8-8df8-08951301ff01)

### Relationships as attributes
If we use the example of the WORKS_FOR relationship:
![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/5ee35625-1fb5-4539-bc77-38eba15bc1f9)

One can think of an attribute called Department of the EMPLOYEE entity type, where the value of Department for each EMPLOYEE entity is (a reference to) the DEPARTMENT entity for which that employee works. Hence, **the value set for this Department attribute is the set of all DEPARTMENT entities, which is the DEPARTMENT entity set.** 

Some ways to describe relationships:
* relationships as attributes: class of data models called **functional data models**.
* Object databases: reference attributes (Inverses)
* Relational databases: foreign keys are a type of reference attribute.
 
### Role Names and Recursive relationships
Role name: role that each entity type plays in each relationship instance.
When various entities participate in a relationship more than once, role names become essential.<br>
Recursive relationships: when an entity is related to another entity that is part of the same entity set.

### 7.4.3 Constraints on Binary Relationship Types
### Cardinality Ratios for Binary Relationships
The cardinality ratio for binary relationship specifies the _maximum_ number of relationship instances that an entity can participate in.<br>
Ratios are easily deducted by comparing 1 instance of group A vs many on group B and viceversa.

**Regular notation**<br>
![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/b50b01c5-14de-4b66-8a00-99c6e26caa96)

**Alternative notation (specify maximum and minimun)**<br>
![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/7ed27bab-c8cd-4594-9c9b-2a93ac8b3ff6)

### Participation constraints and existence dependencies
**Participation constraint (minimum cardinality constr.):** specifies whether the existence of an entity depends on its being related to another entity, this is done via the relationship type.<br>
There are two types of _participation constraints._
* Total participaion (existence dependency): When every entity in a set must have a relation entity association. Is is represented with a **double line** in the regular notation of the ER schema. For example, _every_ employee must be related to a department through a WORKS_FOR relationship.
* Partial participation: Only _part of one set_ is related to another one. For example, part of the set of employee entities are related to some department entity via MANAGES, but not necessarily all. <br>

Cardinality ratio an Participation constraints are also reffered to as **Structural Constraints** of a relationship type. <br>

If the alternative notation is used, no double line is required.

### 7.4.4 Attributes of Relationship types
Basically relationship types can have attributes just as the entity types but wether a n specific relationship set might have attributes or not depends on the cardinality ratio of the relationship and also on the schema designer.

The characteristics are as follows:
* 1:1 Cardinality Ratio: in these cases thre might be some attributes that can be placed on any entity of the relationship and the value will be the same. Here the designer can decide between adding the attribute to one of the entites or to the relationship itself.

* 1:N Cardinality Ratio: This case is the same as the previous one, but the difference is that any value on the relationship can **only be migrated** to the N-side of the relationship. This because each entity in the N-side will be related to only 1 entity on the other side.

* M:N Cardinality Ratio: Relationship attributes appear if an attribute can be determined by the _combination of participating entities_ in a relationship instance, not by any single entity.

## 7.5 Weak entity types
An entity type that has no key attribute is called a **weak entity type**. These are identified by being related to specific entities from another entity type in combination with one of their attribute values. The other entity type is called **identifying** or **owner entity type**. The relationship between an owner entity and a weak entity is called the **identifying relationship**.
A weak entity type _always_ has a participation constraint with respect to its identifying relationship. Not every existence dependency results in a weak entity type. <br>

A weak entity type normally has a **partial key** which is the attribute used to identify weak entities that are related to the same owner entity. The partial key is identified in ER diagrams with a dashed underline. In the worst case, a composite attribute of **all the weak entity's attributes** will be the partial key.<br>

In the ER diagram, a weak entity type can be identified by surrounding their boxes and diamonds in double lines.<br>

Sometimes weak entity types can be represented as a complex(composite, multivalued) attribute. If the weak entity has too many attributes or if the weak entity **paticipates independently** in relatinship types other than its identifying relationship type, the it should not be modeled as a complex attribute.<br>

Any number of levels of a weak entity type can be defined; an owner entity type may be itself a weak entity type.<br>

A weak entity type may have more than one identifying entity type and an identifying relationship type of degree higher than two.

**glossary:**

* identifying - parent entity type - dominant entity type
* weak - child entity type - subordinate entity type
* partial key - discriminator

## 7.7 ER Diagrams, naming conventions and Design issues


## ER Diagram notation

![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/8a538d86-9c29-42ef-885a-015967f6d418)

## Steps for creating an ER model

1. Basic diagrams for each entity
2. Identiify key and composite attributes
3. Define relationships between entities. Composite attributes might lead special relationships.
4. Any kind of redundancy should be avoided when it comes to designing the schema. If redundancy is required at a storage level, it can be itroduced later on.