![Schema](https://i.ibb.co/wcCSM9c/bagel-rising-schema-v1.png)

## Users

| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| Name | string | not null |
| Email | string | unique, not null, indexed |
| Bio | text | |
| HashedPassword | string.binary | not null |
| Avatar | string | |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

## Checkins

## BagelShops 

## Bagels
