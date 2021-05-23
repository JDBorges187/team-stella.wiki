# Database Schema

![Database Schema](https://github.com/JDBorges187/team-stella/blob/main/wiki/database-schema.png?raw=true)

## Users

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| id               | int       | not null, serial, pk |
| first_name       | varchar   | not null             |
| last_name        | varchar   | not null             |
| email            | varchar   | not null, unique     |
| hashed_password  | varchar   | not null             |

## Reviews

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| id               | int       | not null, serial, pk |
| userId           | int       | not null, fk         |
| productId        | int       | not null, fk         |
| rating           | int       |                      |
| review           | varchar   | not null             |

## Products

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| id               | int       | not null, serial, pk |
| name             | varchar   | not null             |
| price            | decimal   | not null             |
| description      | text      | not null             |
| image            | varchar   | not null             |
| categoryId       | int       | not null, fk         |

## Categories

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| id               | int       | not null, serial, pk |
| name             | varchar   | not null             |

## Orders

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| id               | int       | not null, serial, pk |
| userId           | int       | not null, fk         |

## OrderItems

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| id               | int       | not null, serial, pk |
| orderId          | int       | not null, fk         |
| productId        | int       | not null, fk         |
| quantity         | int       | not null             |


