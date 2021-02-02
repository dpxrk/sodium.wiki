# Will be edited for markdown 
[Database Schema](https://dbdiagram.io/d/6014a5cc80d742080a386bc0)

[](https://github.com/dpxrk/sodium/wiki/Database-Schema#Users) `Users`
-------------------------------------------------------------------------------------------------------------

| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | serial    | not null, primary key |
| firstName    | string    | not null              |
| lastName     | string    | not null              |
| email        | string    | not null, unique      |
| passwordHash | string    | not null              |
| profileImage | string    |                       |
| phoneNumber  | NUMERIC   |                       |
| createdAt    | DATE      | not null              |
| updatedAt    | DATE      | not null              |






[](https://github.com/dpxrk/sodium/wiki/Database-Schema#Comments) `Comments`
----------------------------------------------------------------------------------------------------
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | SERIAL    | not null, primary key |
| userId      | int       | foreign key, not null |
| articleId   | int       | foreign key, not null |
| title       | STRING    |                       |
| createdAt   | DATE      | not null              |
| updatedAt   | DATE      | not null              |



[](https://github.com/dpxrk/sodium/wiki/Database-Schema#Articles) `Articles`
------------------------------------------------------------------------------------------------------------
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | SERIAL    | not null, primary key |
| authorId    | INT       | foreign key, not null |
| title       | STRING    | not null              |
| content     | TEXT      | not null              |
| createdAt   | DATE      | not null              |
| updatedAt   | DATE      | not null              |

[](https://github.com/dpxrk/sodium/wiki/Database-Schema#Salts) `Salts`
---------------------------------------------------------------------------------------------
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | SERIAL    | not null, primary key |
| articleId   | INT       | foreign key, not null |
| userId      | INT       | foreign key, not null |
| createdAt   | DATE      | not null              |
| updatedAt   | DATE      | not null              |

[](https://github.com/dpxrk/sodium/wiki/Database-Schema#Categories) `Categories`
------------------------------------------------------------------------------------------------
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | SERIAL    | not null, primary key |
| type        | TEXT      | not null              |
| createdAt   | DATE      | not null              |
| updatedAt   | DATE      | not null              |

[](https://github.com/dpxrk/sodium/wiki/Database-Schema#Article_Categories) `Article Categories`
-------------------------------------------------------------------------------------------------
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| articleId   | SERIAL    | not null, primary key |
| categoryId  | INT       | not null              |
| createdAt   | DATE      | not null              |
| updatedAt   | DATE      | not null              |
