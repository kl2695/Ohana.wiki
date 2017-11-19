# database schema

## users 



| column name  | data type | details |
| ------------- | ------------- | ------------|
| id | integer  | not null, primary key |
| username  | string  | not null, indexed |
| email | string  | not null, indexed, unique |
| img_url  | string  | content | 
| password_digest  | string  | not null |
| session_token  | string | not null, indexed, unique |
| created_at | datetime  | not null |
| updated_at | datetime  | not null |


## groups 




## user groups 

| column name  | data type | details |
| ------------- | ------------- | ------------|
| id | integer  | not null, primary key |
| user_id  | integer  | not null |
| group_id | integer  | not null, indexed |
| created_at | datetime  | not null |
| updated_at | datetime  | not null |

## friendships 

| column name  | data type | details |
| ------------- | ------------- | ------------|
| id | integer  | not null, primary key |
| first_user_id  | string  | not null, indexed |
| second_user_id | string  | not null, indexed, unique |
| status  | string  | not null |
| created_at | datetime  | not null |
| updated_at | datetime  | not null |

## moments 

| column name  | data type | details |
| ------------- | ------------- | ------------|
| id | integer  | not null, primary key |
| user_id  | string  | not null, indexed |
| body | string  | not null |
| picture  | string  | content |
| created_at | datetime  | not null |
| updated_at | datetime  | not null |



## messages 

| column name  | data type | details |
| ------------- | ------------- | ------------|
| id | integer  | not null, primary key |
| group_id  | integer  | not null |
| time | datetime  | not null |
| created_at | datetime  | not null |
| updated_at | datetime  | not null |



