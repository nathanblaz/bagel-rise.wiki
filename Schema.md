![Schema](https://i.ibb.co/wcCSM9c/bagel-rising-schema-v1.png)

## Users

| ColumnName     | DataType      | Details                   |
| -------------- | ------------- | ------------------------- |
| id             | integer       | not null, primary key     |
| Name           | string        | not null                  |
| Email          | string        | unique, not null, indexed |
| Bio            | text          |                           |
| HashedPassword | string.binary | not null                  |
| Avatar         | string        |                           |
| createdAt      | timestamp     | not null                  |
| updatedAt      | timestamp     | not null                  |

## Checkins

| ColumnName | DataType     | Details               |
| ---------- | ------------ | --------------------- |
| id         | integer      | not null, primary key |
| userId     | integer      | foreign key           |
| shopId     | integer      | foreign key           |
| bagelId    | integer      | foreign key           |
| review     | text         |                       |
| rating     | integer      |                       |
| image      | string       |                       |
| createdAt  | timestamp    |                       |
| updatedAt  | timestamp    |                       |

## BagelShops 

| ColumnName  | DataType  | Details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| name        | string    |                       |
| address     | string    |                       |
| city        | string    |                       |
| state       | string    |                       |
| zipcode     | int       |                       |
| phone       | string    |                       |
| information | text      |                       |
| createdAt   | timestamp |                       |
| updatedAt   | timestamp |                       |

## Bagels

| ColumnName  | DataType  | Details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| bagelType   | string    |                       |
| shopId      | integer   | foreign key           |
| description | string    |                       |
| createdAt   | timestamp |                       |
| createdAt   | timestamp |                       |