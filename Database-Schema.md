## Users

| column name    | data type   | details          |
|----------------|-------------|------------------|
| id             | int         | pk               |
| username       | varchar(50) | unique, not null |
| email          | varchar(50) | unique, not null |
| hashedPassword | varchar(50) | not null         |
| host           | boolean     | not null         |

## Hosts



## Bookings

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | int       | pk           |
| userId      | int       | fk, not null |
| spotId      | int       | fk, not null |
| start_date  | date      | not null     |
| end_date    | date      | not null     |

`userId` references users table,
`spotId` references spots table

## Reviews

| column name | data type    | details      |
|-------------|--------------|--------------|
| id          | int          | pk           |
| userId      | int          | fk, not null |
| spotId      | int          | fk, not null |
| message     | varchar(250) | not null     |
| star_rating | int(2, 1)    | not null     |

`userId` references users table,
`spotId` references spots table

## Spots

| column name | data type    | details  |
|-------------|--------------|----------|
| id          | int          | pk       |
| userId      | int          | fk       |
| description | varchar(250) | not null |
| address     | varchar(50)  | not null |
| avg_rating  | int(2, 1)    | not null |

`userId` references users table, identifies the host of the spot

## Images

| column name | data type    | details      |
|-------------|--------------|--------------|
| id          | int          | pk           |
| spotId      | int          | fk, not null |
| img         | varchar(250) | not null     |

`spotId` references spots table

## Amenities

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | int       | pk           |
| spotId      | int       | fk, not null |
| hair_dryer  | boolean   | not null     |
| hot_water   | boolean   | not null     |
| hangers     | boolean   | not null     |
| bed_linens  | boolean   | not null     |
| iron        | boolean   | not null     |
| tv          | boolean   | not null     |
| heating     | boolean   | not null     |
| smoke_alarm | boolean   | not null     |
| wifi        | boolean   | not null     |
| parking     | boolean   | not null     |
| kitchen     | boolean   | not null     |

`spotId` references spots table