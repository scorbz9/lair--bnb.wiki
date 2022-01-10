## Users

| column name    | data type   | details          |
|----------------|-------------|------------------|
| id             | int         | pk               |
| username       | varchar(50) | unique, not null |
| email          | varchar(50) | unique, not null |
| hashedPassword | varchar(60) | not null         |

## Bookings

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | int       | pk           |
| userId      | int       | fk, not null |
| spotId      | int       | fk, not null |
| start_date  | date      | not null     |
| end_date    | date      | not null     |

## Reviews

| column name | data type    | details      |
|-------------|--------------|--------------|
| id          | int          | pk           |
| userId      | int          | fk, not null |
| spotId      | int          | fk, not null |
| message     | varchar(250) | not null     |
| star_rating | int(2, 1)    | not null     |

