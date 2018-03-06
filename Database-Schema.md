disMike Database Schema

**Users**

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ----------------------- |
| id             | Integer       | primary key, not null   |
| username       | String        | not null                |
| email          | String        | not null                |
| session_token  | String        | not null                |
| password_digest| String        | not null                |     
| img_url        | String        |                         |
| timestamp      | datetime      | not null                |


***

**Server**

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ----------------------- |
| id             | Integer       | primary key, not null   |
| name           | String        | not null                |  
| img_url        | String        |                         |
| timestamp      | datetime      | not null                |

***

**Channels**

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ----------------------- |
| id             | Integer       | primary key, not null   |
| name           | String        | not null                |
| server_id      | Integer       | foreign key, not null   |   
| timestamp      | datetime      | not null                |

***

**Messages**

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ----------------------- |
| id             | Integer       | primary key, not null   |
| body           | Integer       | not null                |
| author_id      | Integer       | foreign key, not null   |   
| dm_channel_id  | Integer       | foreign key, not null   |
| message_type   | Boolean       | not null                |      
| timestamp      | datetime      | not null                |     


***

**ServerSubscription**

| Column Name           | Data Type     | Details                 |
| --------------------- | ------------- | ----------------------- |
| id                    | Integer       | primary key, not null   |
| user_id               | String        | foreign key, not null   | 
| server_id             | String        | foreign key, not null   | 
| timestamp             | datetime      | not null                |

***

**DirectMessages**

| Column Name           | Data Type     | Details                 |
| --------------------- | ------------- | ----------------------- |
| id                    | Integer       | primary key, not null   |
| user_id               | Integer       | foreign key, not null   |


