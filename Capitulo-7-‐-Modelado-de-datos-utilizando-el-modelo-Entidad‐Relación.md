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

Value sets of an attribute: Is the domain of each attribute. Not tipically specified in ER diagrams. Commonly are basic data types (int, str, bool, float) also including date, time and other types specific for databases.

![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/db4a54f6-59df-4909-a16a-4d26c41b7322)

* For single-valued attributes A(e) is restricted to being a singleton.

![image](https://github.com/MauNav04/BasesdeDatos-fogueo/assets/50973343/935376a9-81ca-49fb-8cdb-45d77162d554)

¿What is a cartesian product?

