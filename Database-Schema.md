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
| name        | varchar(50)  | not null              |
| artist      | varchar(50)  | not null              |
| lyrics      | varchar(250) | not null              |
| avgRating   | integer      | not null              |
| description | varchar(250) | not null              |
| image       | varchar      | not null              |

## jinglelist

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | string    | not null, primary key |
| jingleId    | integer   | not null, foreign key |
| listId      | integer   | not null, foreign key |

`jingleId` references jingles table,
`listId` references list table,

## list

| column name | data type   | details               |
|-------------|-------------|-----------------------|
| id          | string      | not null, primary key |
| name        | varchar(50) | not null              |
| userId      | integer     | not null, foreign key |

`userId` references users table,

## users

| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | not null, primary key |
| name           | varchar(255) | not null              |
| email          | varchar(50)  | not null              |
| hashedPassword | varchar(50)  | not null              |