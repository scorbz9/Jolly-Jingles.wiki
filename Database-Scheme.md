
## users
| column name | data type | details               |
|-------------|-----------|-----------------------|
| **id**          | integer   | not null, primary key |
| name        | string    | not null              |
| email       | string    | not null, unique      |

## reviews
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | string    | not null, primary key |
| rating      | integer   | not null, unique      |
| message     | string    | not null              |
| jingleId    | integer   | not null, foreign key |
| userId      | integer  | not null, foreign key |