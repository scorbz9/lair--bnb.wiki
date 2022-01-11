## Users

| column name    | data type   | details          |
|----------------|-------------|------------------|
| id             | int         | pk               |
| username       | varchar(50) | unique, not null |
| email          | varchar(50) | unique, not null |
| hashedPassword | varchar(50) | not null         |
| host           | boolean     | not null         |

## Bookings

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | int       | pk           |
| userId      | int       | fk, not null |
| spotId      | int       | fk, not null |
| startDate   | date      | not null     |
| endDate     | date      | not null     |

`userId` references users table,
`spotId` references spots table

## Reviews

| column name | data type    | details      |
|-------------|--------------|--------------|
| id          | int          | pk           |
| userId      | int          | fk, not null |
| spotId      | int          | fk, not null |
| message     | varchar(250) | not null     |
| starRating  | int          | not null     |

`userId` references users table,
`spotId` references spots table

## Spots

| column name  | data type    | details  |
|--------------|--------------|----------|
| id           | int          | pk       |
| userId       | int          | fk       |
| description  | varchar(250) | not null |
| address      | varchar(100) | not null |
| pricePerNight| int          | not null |

`userId` references users table, identifies the host of the spot

## Images

| column name | data type    | details      |
|-------------|--------------|--------------|
| id          | int          | pk           |
| spotId      | int          | fk, not null |
| imgURL      | varchar(250) | not null     |

`spotId` references spots table

## Amenities

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | int       | pk           |
| spotId      | int       | fk, not null |
| hairDryer   | boolean   | not null     |
| hotWater    | boolean   | not null     |
| hangers     | boolean   | not null     |
| bedLinens   | boolean   | not null     |
| iron        | boolean   | not null     |
| tv          | boolean   | not null     |
| heating     | boolean   | not null     |
| smokeAlarm  | boolean   | not null     |
| wifi        | boolean   | not null     |
| parking     | boolean   | not null     |
| kitchen     | boolean   | not null     |

`spotId` references spots table