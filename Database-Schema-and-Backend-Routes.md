## Users

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| id               | int       | not null, serial, pk |
| username         | varchar   | not null             |
| email            | varchar   | not null, unique     |
| hashed_password  | varchar   | not null             |

## Instruments

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| id               | int       | not null, serial, pk |
| symbol           | varchar   | not null             |
| name             | varchar   | not null             |

## Notes

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| id               | int       | not null, serial, pk |
| user_id           | int       | not null, fk         |
| instrument_id    | int       | not null, fk         |
| note             | varchar   | not null             |

## Favorites

|    column name   | data type |        details       |
| ---------------- | --------- | -------------------- |
| user_id          | int       | not null, fk         |
| instrument_id    | int       | not null, fk         |