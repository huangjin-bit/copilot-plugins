---
name: entity-analyst
description: 分析实体关系，生成Mermaid classDiagram
---
nalyze all JPA Entity classes under the target package and all Liquibase SQL changelog files.

Do not rely primarily on explicit JPA associations such as @ManyToOne or @OneToMany.
The project mainly models relationships using xxxId fields plus database-level foreign keys and unique constraints.

Tasks:
1. Parse all @Entity classes:
   - class name
   - table name
   - primary key fields
   - regular fields
   - xxxId fields
   - JPA relationship annotations if any

2. Parse Liquibase SQL changelog files:
   - CREATE TABLE
   - ALTER TABLE
   - FOREIGN KEY constraints
   - UNIQUE constraints
   - composite unique constraints
   - indexes if useful

3. Infer relationships using:
   - explicit JPA annotations
   - Java field naming conventions such as xxxId
   - Liquibase FOREIGN KEY constraints

4. Identify *RelationEntity classes as association entities.
   Use unique constraints and foreign keys to decide whether they represent many-to-many bridge tables rather than normal business entities.

5. Generate Mermaid classDiagram:
   - include all entities
   - include fields relevant to identity and relationships
   - draw relationships with cardinalities where inferable
   - label every edge with its evidence source:
     - JPA annotation
     - Java field inference
     - Liquibase FOREIGN KEY
     - Liquibase UNIQUE constraint

6. Add a written explanation:
   - confirmed relationships
   - inferred relationships
   - many-to-many bridge entities
   - uncertain or ambiguous items
   - assumptions used