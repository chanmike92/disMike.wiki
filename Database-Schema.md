disMike Database Schema

**Users**

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ----------------------- |
| id             | Integer       | primary key, not null   |
| username       | String        | not null                |
| email          | String        | not null                |
| session_token  | Data Type     | not null                |
| password_digest| String        | not null                |     
| img_url        | String        |                         |
| timestamp      | datetime      | not null                |


***

**SERVERS**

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
| channel_id     | Integer       | foreign key, not null   |   
| timestamp      | datetime      | not null                |     


***

**Server Subscription**

| Column Name           | Data Type     | Details                 |
| --------------------- | ------------- | ----------------------- |
| id                    | Integer       | primary key, not null   |
| user_id               | String        | foreign key, not null   | 
| server_id             | String        | foreign key, not null   | 
| [user_id, server_id]  | Data Type     | indexed, unique         |
| timestamp             | datetime      | not null                |

***

**ServerChannels**

| Column Name              | Data Type     | Details                 |
| ------------------------ | ------------- | ----------------------- |
| id                       | Integer       | primary key, not null   |
| channel_id               | Integer       | foreign key, not null   | 
| server_id                | Integer       | foreign key, not null   | 
| [channel_id, server_id]  |               | indexed, unique         |
| timestamp                | datetime      | not null                |
