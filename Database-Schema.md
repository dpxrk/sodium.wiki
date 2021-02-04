# [Sodium Schema](https://dbdiagram.io/d/6014a5cc80d742080a386bc0)

Schema for PostgresQL using Sequelize ORM

[](https://github.com/dpxrk/sodium/wiki/Database-Schema#Users) `Users`
-------------------------------------------------------------------------------------------------------------

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | serial    | not null, primary key |
| firstName    | string    | not null              |
| lastName     | string    | not null              |
| email        | string    | not null, unique      |
| passwordHash | string    | not null, binary      |
| profileImage | string    |                       |
| phoneNumber  | NUMERIC   | unique                |
| createdAt    | DATE      | not null, defaultValue|
| updatedAt    | DATE      | not null, defaultValue|

-   unique index on `email`
-   unique index on `phoneNumber`
-   Sequelize `hasMany` `Salts` association
-   Sequelize `hasMany` `Articles` association
-   Sequelize `hasMany` `Comments` association



[](https://github.com/dpxrk/sodium/wiki/Database-Schema#Comments) `Comments`
----------------------------------------------------------------------------------------------------
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | SERIAL    | not null, primary key |
| userId      | int       | foreign key, not null |
| articleId   | int       | foreign key, not null |
| content     | TEXT      | not null              |
| createdAt   | DATE      | not null, defaultValue|
| updatedAt   | DATE      | not null, defaultValue|

-   Sequelize `belongsTo` `Users` association
-   Sequelize `belongsTo` `Articles` association


[](https://github.com/dpxrk/sodium/wiki/Database-Schema#Articles) `Articles`
------------------------------------------------------------------------------------------------------------
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | SERIAL    | not null, primary key |
| authorId    | INT       | foreign key, not null |
| title       | STRING    | not null              |
| content     | TEXT      | not null              |
| image       | STRING    | not null              |
| createdAt   | DATE      | not null, defaultValue|
| updatedAt   | DATE      | not null, defaultValue|

-   Sequelize `hasMany` `Comments` association
-   Sequelize `hasMany` `Salts` association
-   Sequelize belongsToMany `Categories` through `Article_category` association 


[](https://github.com/dpxrk/sodium/wiki/Database-Schema#Salts) `Salts`
---------------------------------------------------------------------------------------------
| Column Name | Data Type | Details                       |
|-------------|-----------|-------------------------------|
| id          | SERIAL    | not null, primary key         |
| articleId   | INT       | foreign key, not null, unique |
| userId      | INT       | foreign key, not null, unique |
| createdAt   | DATE      | not null, defaultValue        |
| updatedAt   | DATE      | not null, defaultValue        |

-   Sequelize `belongsTo` `Articles` association
-   Sequelize `belongsTo` `Users` association


[](https://github.com/dpxrk/sodium/wiki/Database-Schema#Categories) `Categories`
------------------------------------------------------------------------------------------------
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | SERIAL    | not null, primary key |
| type        | TEXT      | not null              |
| createdAt   | DATE      | not null, defaultValue|
| updatedAt   | DATE      | not null, defaultValue|

-   Sequelize `hasMany` `Article_categories` association
-   Sequelize `belongsToMany` `Articles` through `Article_Categories` association 


[](https://github.com/dpxrk/sodium/wiki/Database-Schema#Article_Categories) `Article Categories`
-------------------------------------------------------------------------------------------------
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | SERIAL    | not null, primary key |
| articleId   | INT       | not null, foreign key |
| categoryId  | INT       | not null              |
| createdAt   | DATE      | not null, defaultValue|
| updatedAt   | DATE      | not null, defaultValue|

-   Sequelize `belongsToMany` `Articles` through `Article_category` association 

