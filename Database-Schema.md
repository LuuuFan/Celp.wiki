### Users
| ColumnName    | DataType      | Details   |
| :------------:|:-------------:| :--------:|
|id|integer|not null, primary key|
|username|string|not null, unique|
|email|string|not null, unique|
|password_digest|string|not null|
|session_token|string|not null, unique, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|
|img_url|string|(bonus)|

### Biz
| ColumnName    | DataType      | Details   |
| :------------:|:-------------:| :--------:|
|id|integer|not null, primary key|
|biz_name|string|not null|
|address|string|not null, unique|
|city|string|not null|
|img_url|string|(bonus)|
|created_at|datetime|not null|
|updated_at|datetime|not null|

### Images
| ColumnName    | DataType      | Details   |
| :------------:|:-------------:| :--------:|
|id|integer|not null, primary key|
|img_url|string|not null|
|biz_id|integer|not null, indexed, foreign key reference from biz|
|user_id|integer|not null, indexed, foreign key reference from user|
|created_at|datetime|not null|
|updated_at|datetime|not null|

### Reviews
| ColumnName    | DataType      | Details   |
| :------------:|:-------------:| :--------:|
|id|integer|not null, primary key|
|body|text|not null|
|rating|integer|not null, indexed, range from 1 to 5 inclusive|
|biz_id|integer|not null, foreign key reference from biz|
|user_id|integer|not null, foreign key reference from user|
|created_at|datetime|not null|
|updated_at|datetime|not null|
