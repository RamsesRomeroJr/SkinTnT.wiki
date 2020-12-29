## `Visual` 
---
![database image](https://github.com/RamsesRomeroJr/SkinTnT/blob/main/database.png)

## `Users`
---
| Name | Datatype | Details |
| ---  | -------- | ------- | 
| id   | integer  | not null|
| username | string | not null, unique| 
| email| string   | not null, unique|
| hashedPassword| bytea | not null|
| createdAt | date| |
|updatedAt | date | | 

* hasMany `Bookings` association

## `Spots`
---
| Name | Datatype | Details |
| ---  | -------- | ------- | 
| id   | integer  | not null|
| name | string | not null| 
| longitude | decimal   | not null |
| latitude | decimal | not null|
| street | string | not null |
| state | string | not null | 
| zipcode | integer | not null |

*hasMany `Openings` association 

## `Openings`
---
| Name | Datatype | Details |
| ---  | -------- | ------- | 
| id   | integer  | not null|
| spotId | integer| not null| 
| start | date    | not null |
| end   | date    | not null |

*belongsTo `Spots` association

*hasOne `Bookings` association

## `Bookings`
---
| Name | Datatype | Details |
| ---  | -------- | ------- | 
| id   | integer  | not null|
| userId | integer | not null| 
| openingId | integer | not null|
|active | boolean | default: true, not null|
| rating| integer | |
| review | string | |

*belongsTo `Users` association

*belongsTo `Openings` association