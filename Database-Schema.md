# Users
|column name| Data type | details| 
|-----------|-----------|--------|
| id | integer| not null, primary key|
|Username|string| not null
|email|string| not null
|password_digest|string|not null
|session_token|string|
|Points|integer
|timestamps|

**index on username, unique:true
**index on password_digest, unique:true

# Restaurants
|column name| Data type | details| 
|-----------|-----------|--------|
|id|integer|not null, primary key      
|Name|string|not null
|Image_url|string
|Description|string
|location|string|not null
|cuisine|string
|price|integer|not null
|menu_url|string|

**index on name, unique:true

# Availabilities
|column name| Data type | details| 
|-----------|-----------|--------|
|id|integer|not null, primary key
|restaurant_id|integer|not null
|time|time|not null
|maxppl|integer
|taken|boolean

**index on restaurant_id, foreign key

# Reservations - JOIN TABLE
|column name| Data type | details| 
|-----------|-----------|--------|
|id |integer|not null, primary key
|user_id|integer| not null
|availability_id|integer| not null
|timestamps|

**index on user_id, foreign key
**index on availability_id, foreign key

# Reviews 
|column name| Data type | details| 
|-----------|-----------|--------|
|id |integer|not null, primary key
|user_id|integer| not null
|restaurant_id|integer| not null
|review body| text| 
|review stars| integer| not null

**index on user_id, foreign key
**index on restaurant_id, foreign key

# Images
|column name| Data type | details| 
|-----------|-----------|--------|
|id |integer|not null, primary key

# Restaurant Images JOIN TABLE
|column name| Data type | details| 
|-----------|-----------|--------|
|id |integer|not null, primary key
|restaurant_id| integer| not null
|image_id| integer| not null

**index on image_id, foreign key
**index on restaurant_id, foreign key


