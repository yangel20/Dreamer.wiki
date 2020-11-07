# Schema

### users

|Column name|Data Type|Details|
|---|---|---|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|


### Photos

|Column name|Data Type|Details|
|---|---|---|
|id|integer|not null, primary key|
|   |   |   |
|   |   |   |
|created_at|datetime|not null|
|updated_at|datetime|not null|


### Albums

|Column name|Data Type|Details|
|---|---|---|
|id|integer|not null, primary key|
|   |   |   |
|   |   |   |
|created_at|datetime|not null|
|updated_at|datetime|not null|



### Comments

|Column name|Data Type|Details|
|---|---|---|
|id|integer|not null, primary key|
|   |   |   |
|   |   |   |
|created_at|datetime|not null|
|updated_at|datetime|not null|