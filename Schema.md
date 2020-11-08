# Schema

### users

|Column name|Data Type|Details|
|---|---|---|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|


### Photos

|Column name|Data Type|Details|
|---|---|---|
|id|integer|not null, primary key|
|title|string|not null|
|description|text|not null|
|user_id|not null|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|


### Albums

|Column name|Data Type|Details|
|---|---|---|
|id|integer|not null, primary key|
|head|string|not null|
|user_id|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|



### Comments

|Column name|Data Type|Details|
|---|---|---|
|id|integer|not null, primary key|
|body|string|not null|
|user_id|integer|not null|
|photo_id|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|