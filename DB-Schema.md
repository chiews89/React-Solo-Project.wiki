DB Schema

![image](https://user-images.githubusercontent.com/90011085/152721088-c4f22ec4-0fc3-4469-9a07-fa5900bf37ed.png)

# Tables

**Users**

| Column Name | Data Type | Details |
| ------------- | ------------- | ------- |        
| id | integer | not null, pk |
| userName | string | not null, maxLength: 30, unique |
| email | string | not null, maxLength:30, unique |
| hashedPassword | string |not null, maxLength: 30 |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null | 

