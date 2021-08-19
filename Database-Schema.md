[GoodSeeds database](https://dbdiagram.io/d/610078502ecb310fc3b29d18)

# **Database Schema**

## `users`

| column name  | data type  | details                   |
|--------------|------------|---------------------------|
| id           | integer    | not null, primary key     |
| username     | string     | not null, unique          |
| firstName    | string     | not null                  |
| lastName     | string     | not null                  |
| email        | string     | not null, unique          |
| imgUrl       | string     | not null                  |
| hashPassword | string     | not null                  |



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
| imgUrl        | string    | not null                               |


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
| userId        | integer   | not null, foreign key |

* `plantId` references `plants` table
* `userId` references `users` table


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

```
// Creating tables 
Table users { 
id int [pk, increment] // auto-increment 
email varchar
username varchar
firstName varchar
lastName varchar
hashedPassword varchar 
imgUrl varchar
createdAt timestamp 
updatedAt timestamp

}

Table shelves { 
id int [pk, increment] // auto-increment 
name varchar
userId int 
createdAt timestamp 
updatedAt timestamp 
  
}

Table comments { 
id int [pk, increment] // auto-increment 
commentText varchar
userId int
shelfId int
likeCount int
createdAt timestamp 
updatedAt timestamp 
  
}

Table plants { 
id int [pk, increment] // auto-increment 
name varchar
scientificName varchar
imgUrl varchar 
createdAt timestamp 
updatedAt timestamp 
  
}


Table plantsToShelves { 
id int [pk, increment] // auto-increment 
plantId int
shelfId int
}

Table reviews { 
id int [pk, increment] // auto-increment 
rating int
reviewText varchar
plantId int
userId int
name varchar
createdAt timestamp 
updatedAt timestamp 
  
}

Table tags { 
id int [pk, increment] // auto-increment 
tagName varchar
}

// Users to boards (many to many)
Table tagsToPlants {
  id int [pk, increment] // auto-increment 
  plantId int
  tagId int
}

// Creating references 
// You can also define relaionship separately 
// > many-to-one; < one-to-many; - one-to-one 


Ref: shelves.userId > users.id
Ref: comments.userId > users.id
Ref: comments.userId > shelves.id
Ref: plantsToShelves.plantId > plants.id
Ref: plantsToShelves.shelfId > shelves.id
Ref: reviews.plantId > plants.id
Ref: reviews.userId > users.id
Ref: tagsToPlants.plantId > plants.id
Ref: tagsToPlants.tagId > tags.id
```
