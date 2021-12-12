## reviews

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | primary key, not null |
| rating      | integer      | not null              |
| message     | varchar(250) | not null              |
| jingleId    | integer      | foreign key, not null |
| userId      | integer      | foreign key, not null |

`userId` references users table,
`jingleId` references jingle table

## jingles

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| name        | VARCHAR(50)  | not null              |
| artist      | VARCHAR(50)  | not null              |
| lyrics      | VARCHAR(250) | not null              |
| avgRating   | integer      | not null              |
| description | VARCHAR(250) | not null              |
| image       | VARCHAR      | not null              |

## jinglelist

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | string    | not null, primary key |
| jingleId    | integer   | not null, foreign key |
| listId      | integer   | not null, foreign key |

## list

| column name | data type   | details               |
|-------------|-------------|-----------------------|
| id          | string      | not null, primary key |
| name        | VARCHAR(50) | not null              |
| userId      | integer     | not null, foreign key |

## users

| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | not null, primary key |
| name           | VARCHAR(255) | not null              |
| email          | VARCHAR(50)  | not null              |
| hashedPassword | VARCHAR(50)  | not null              |