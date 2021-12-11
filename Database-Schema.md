## reviews

| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | primary key, not null |
| rating      | integer      | not null              |
| message     | varchar(250) | not null              |
| jingleId    | integer      | foreign key, not null |
| userId      | integer      | foreign key, not null |

`userId` references users table

`jingleId` references jingle table