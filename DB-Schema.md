DB Schema

![image](https://user-images.githubusercontent.com/90011085/152721088-c4f22ec4-0fc3-4469-9a07-fa5900bf37ed.png)

# Tables

# Users

| Column Name | Data Type | Details |
| ------------- | ------------- | ------- |        
| id | integer | not null, pk |
| userName | varchar | not null, maxLength: 30, unique |
| email | varchar | not null, maxLength:30, unique |
| hashedPassword | string |not null, maxLength: 30 |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null | 

# Bookings

| Column Name | Data Type | Details |
| ------------- | ------------- | ------- |        
| id | integer | not null, pk |
| spotId | integer | not null, fk |
| userId | integer | not null, fk |
| startDate | datetime | not null |
| endDate | datetime | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

# Reviews

| Column Name | Data Type | Details |
| ------------- | ------------- | ------- |        
| id | integer | not null, pk |
| userId | integer | not null, fk |
| spotId | integer | not null, fk |
| review | text | not null |
| createdAt| timestamp | not null |
| updatedAt | timestamp | not null |

# Spots

| Column Name | Data Type | Details |
| ------------- | ------------- | ------- |        
| id | integer | not null, pk |
| userId | integer | not null, fk |
| description | text | not null |
| address | varchar | not null |
| city | varchar | not null |
| state | varchar | not null |
| country | varchar | not null |
| price | decimal | not null |
| createdAt| timestamp | not null |
| updatedAt | timestamp | not null |

# Images

| Column Name | Data Type | Details |
| ------------- | ------------- | ------- |        
| id | integer | not null, pk |
| spotId | integer | not null, fk |
| url | varchar | not null |
| createdAt| timestamp | not null |
| updatedAt | timestamp | not null |

