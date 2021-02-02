# Will be edited for markdown 
[Database Schema](https://dbdiagram.io/d/6014a5cc80d742080a386bc0)

# Users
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