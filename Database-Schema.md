[GoodSeeds database](https://dbdiagram.io/d/60b020b6b29a09603d16e48b)

# **Database Schema**

## `users`

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| id           | integer   | not null, primary key     |
| name         | string    | not null,                 |
| email        | string    | not null, indexed, unique |
| imgUrl       | string    |                           |
| hashPassword | string    | not null                  |

* index on `email, unique: true`


## `shelves`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| name        | string    | not null              |

* `userId` references `users` table


## `comments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| commentText   | string    | not null              |
| userId        | integer   | not null, foreign key |
| shelfId       | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| likeCount     | integer   | not null              |

* `userId` references `users` table
* `shelfId` references `shelves` table


## `plants`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| name          | string    | not null                       |
| scientificName| string    | not null                       |
| imgUrl        | string    |                                |


## `plantsToShelves`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| plantId       | integer   | not null, foreign key |
| shelfId       | integer   | not null, foreign key |

* `plantId` references `plants` table
* `shelfId` references `shelves` table


## `reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| rating        | int       | not null              |
| reviewText    | string    |                       |
| plantId       | integer   | not null, foreign key |
| shelfId       | integer   | not null, foreign key |

* `plantId` references `plants` table
* `shelfId` references `shelves` table


## `tags`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| tagName       | string    | not null                       |


## `tagsToPlants`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| plantId       | integer   | not null, foreign key |
| tagId         | integer   | not null, foreign key |

* `plantId` references `plants` table
* `tagId` references `tags` table
