**# Users**

| Column Name | Data Type | Details |
| ------------- | ------------- | ------- |        
| id | integer | not null, pk |
| userName | string | not null, maxLength: 30, unique |
| email | string | not null, maxLength:30, unique |
| hashedPassword | string |not null, maxLength: 30 |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null | 