### 1 NF 

Must have single value in each cell


### 2 NF 

All fields must be depend on one field - primary key.

### 3 NF 

Means one field must not depend on other than primary key. Only primary key must be able to determine the field.

### 4 NF 

No multi value dependency. It reduces the redundancy. 

### 5 NF 

Fifth normal form (5NF), also known as project-join normal form (PJ/NF) is a level of database normalization designed to reduce redundancy in relational databases recording multi-valued facts by isolating semantically related multiple relationships. A table is said to be in the 5NF if and only if every non-trivial join dependency in that table is implied by the candidate keys.

A join dependency *{A, B, … Z} on R is implied by the candidate key(s) of R if and only if each of A, B, …, Z is a superkey for R.[1]