[PDF Version](https://github.com/lvergergsk/BibGallery-FrontEnd/files/1779496/deliverable3.pdf)

# Model Transformation

![Our original ER Diagram (See Deliverable 2)](https://user-images.githubusercontent.com/8650023/36652906-cbdfc510-1a7f-11e8-8e68-3ac389e2633f.png)

Our original Entity-Relationship Diagram is shown as above. To transfrom the ER
Model, we simplify it in several by combine similar entities and relationships.
- we merge all the subtypes of **Publication** into one entity, and
all the subtypes of **Collection** into one entity. Consequently, the
"Publication.ID" is a foreign key of **Collection**.
- All three kinds of relatonship *collect* are merged in one, and since
*collect* is a 1-m relationship, we furtherly transform it as an attribute, 
the **Publication.in_collection**, which is a foreign key from **Collection**.
- We combined the **Author**
and **Editor** into **Person**, and *write* and *edit* are merged into *publish* relation
distincted by "type" attribute.
- Since name is a multi-valued attribute, we add another *has* relation into the
  schema, where the "name" and ""Person.ID" is the primary key.

The result ER Diagram is shown below:

![Transformed ER Diagram](https://user-images.githubusercontent.com/8650023/36958330-8917d05c-2000-11e8-83a4-f4685756c348.png)

# Relation Schema
We write our relation schema according to the transformed ER Diagram. (See the
UML diagram below):

- Person (**person_id**: `NUMBER`, affliation: `VARCHAR2(200)`, homepage: `VARCHAR(200)`)
- Publication(**publication_id**: `NUMBER`, in_collection: `NUMBER`, title:
  VARCHAR2(200), year: `INTERGER`, pages: `INTERGER`, ee: `VARCHAR2(200)`, url:
  `VARCHAR2(200)`, type: `VARCHAR2(32)`)
- Collection(**publication_id**: `NUMBER`, booktitle: `VARCHAR2(200)`, publisher:
  `VARCHAR2(200)`,volume: `INTEGER`)
- Name(**name**: `VARCHAR2(200)`, person_id: `NUMBER**)
- Publish(**person_id**: `NUMBER`, **publication_id**: `NUMBER`, type: `VARCHAR2(32)`)
- Coauthor(**predecessor**: `NUMBER`, **successor**: `NUMBER`)
- Cite(**predecessor**: `NUMBER`, **successor**: `NUMBER`)

## Notes
- In **Publication**, the "type" can be `book`, `proceeding`, `journal`, `article`,
  `inproceeding`, and `incollection`. An article is collected inside a book, an inproceeding
  is collected inside a proceeding and an incollection is collected inside a collection. These relations
  are represented by the self referencing foreign key of "in_collection".
- Inside **Collection**, more attributes about books, proceedings and journals are stored.
- In *publish*, type can be "write" or "edit".

![The UML Diagram of relation schema](https://user-images.githubusercontent.com/24945742/36874841-6dfb47e0-1d7b-11e8-85e7-6428d3add977.jpg)

# Commands & Screenshots

## Publication

``` SQL
CREATE TABLE publication (
  publication_id NUMBER,
  in_collection  NUMBER,

  title          VARCHAR2(200),
  year           INTEGER,
  pages          INTEGER,
  ee             VARCHAR2(200),
  url            VARCHAR2(200),
  type           VARCHAR2(32),

  CONSTRAINT ck_type_publication
  CHECK (type = 'inproceeding' OR type = 'incollection' OR type = 'article' OR
         type = 'book' OR type = 'proceeding' OR type = 'journal'),

  CONSTRAINT pk_publication
  PRIMARY KEY (publication_id),

CONSTRAINT fk_collection_publlication
FOREIGN KEY (in_collection)
REFERENCES publication(publication_id)
);
```

![Publication SQL](https://user-images.githubusercontent.com/8650023/36958225-e06cc2a0-1fff-11e8-88d8-dc01b54434c4.png)

![Publication Table](https://user-images.githubusercontent.com/8650023/36958226-e07b4884-1fff-11e8-9516-169f48a29204.png)

## Person

``` SQL
CREATE TABLE person (
  person_id   NUMBER,

  affiliation VARCHAR2(200),
  homepage    VARCHAR(200),

  CONSTRAINT pk_person
  PRIMARY KEY (person_id)
);
```

![**Person** SQL](https://user-images.githubusercontent.com/8650023/36958200-c361a5b8-1fff-11e8-815c-524305ae7806.png)

![**Person** Table](https://user-images.githubusercontent.com/8650023/36958201-c3727bc2-1fff-11e8-8152-9b115302d5dc.png)

## Collection

```SQL
CREATE TABLE collection (
  publication_id NUMBER,

  booktitle      VARCHAR2(200),
  publisher      VARCHAR2(200),
  volume         INTEGER,


  CONSTRAINT pk_collection
  PRIMARY KEY (publication_id),

  CONSTRAINT fk_publication_collection
  FOREIGN KEY (publication_id)
  REFERENCES publication (publication_id)
);
```

![**Collection** SQL](https://user-images.githubusercontent.com/8650023/36958184-a762ce1e-1fff-11e8-8ce2-5f13382c1ac6.png)

![**Collection** Table](https://user-images.githubusercontent.com/8650023/36958185-a770e558-1fff-11e8-9cd4-fdee6cc22456.png)

## Name

```SQL
CREATE TABLE name (
  name      VARCHAR2(200),
  person_id NUMBER,

  CONSTRAINT pk_name
  PRIMARY KEY (name),

  CONSTRAINT fk_person_name
  FOREIGN KEY (person_id)
  REFERENCES person (person_id)
);
```

![**Name** SQL](https://user-images.githubusercontent.com/8650023/36958137-55168952-1fff-11e8-88d8-5899bdaf429a.png)

![**Name** Table](https://user-images.githubusercontent.com/8650023/36958136-5508a350-1fff-11e8-8774-e3ad5dc3ab28.png)

## Publish

```SQL
CREATE TABLE publish (
  person_id      NUMBER,
  publication_id NUMBER,
  type           VARCHAR2(32),

  CONSTRAINT ck_type_publish
  CHECK (type = 'write' OR type = 'edit'),

  CONSTRAINT pk_edit
  PRIMARY KEY (person_id, publication_id),

  CONSTRAINT fk_editor_edit
  FOREIGN KEY (person_id)
  REFERENCES person (person_id),

  CONSTRAINT fk_publication_edit
  FOREIGN KEY (publication_id)
  REFERENCES publication (publication_id)
);
```

![*publish* SQL](https://user-images.githubusercontent.com/8650023/36958125-408c38ce-1fff-11e8-8c57-5c290aa99cf7.png)

![*publish* Table](https://user-images.githubusercontent.com/8650023/36958126-409d7b16-1fff-11e8-8c8c-b0363070ac1b.png)

## Coauthor

```SQL
CREATE TABLE coauthor (
  predecessor NUMBER,
  successor   NUMBER,

  CONSTRAINT pk_coauthor
  PRIMARY KEY (predecessor, successor),

  CONSTRAINT fk_author_coauthor_from
  FOREIGN KEY (predecessor)
  REFERENCES person (person_id),

  CONSTRAINT fk_author_coauthor_to
  FOREIGN KEY (successor)
  REFERENCES person (person_id)
);
```
![*coauthor* SQL](https://user-images.githubusercontent.com/8650023/36958066-c5fcfa80-1ffe-11e8-9f51-9358b3cfcf05.png)

![*coauthor* Table](https://user-images.githubusercontent.com/8650023/36958072-da093cd2-1ffe-11e8-8646-53375ca5218b.png)

## Cite

```SQL
CREATE TABLE cite (
  predecessor NUMBER,
  successor   NUMBER,

  CONSTRAINT pk_cite
  PRIMARY KEY (predecessor, successor),

  CONSTRAINT fk_publication_cite_from
  FOREIGN KEY (predecessor)
  REFERENCES publication (publication_id),

  CONSTRAINT fk_publication_cite_to
  FOREIGN KEY (successor)
  REFERENCES publication (publication_id)
);
```

![*cite* SQL](https://user-images.githubusercontent.com/8650023/36958048-9ed2f7a2-1ffe-11e8-9c43-33bb2e094294.png)

![*cite* Table](https://user-images.githubusercontent.com/8650023/36958054-a991d8ca-1ffe-11e8-854d-443476abe183.png)

