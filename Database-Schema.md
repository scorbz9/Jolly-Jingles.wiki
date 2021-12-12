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

## Jinglelist

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | string    | not null, primary key |
| jingleId    | integer   | not null, foreign key |
| listId      | integer   | not null, foreign key |

## List

| column name | data type   | details               |
|-------------|-------------|-----------------------|
| id          | string      | not null, primary key |
| name        | VARCHAR(50) | not null              |
| userId      | integer     | not null              |