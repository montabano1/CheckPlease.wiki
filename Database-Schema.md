# Users
### -id        ----- integer, not null, primary key
### -Username  ----- string
### -email     ----- string
### -password_digest----- string
### -session_token ----- string
### -Points  ------- integer
### -timestamps
**index on username, unique:true
**index on password_digest, unique:true

# Restaurants
### -id        ----- integer, not null, primary key      
### -Name      ----- string
### -Image_url  ----- string
### -Description  ----- string
### -location     ----- string
### -cuisine ----- string
**index on name, unique:true

# Availabilities
### -id        ----- integer, not null, primary key
### -restaurant_id ----- integer
### -time        ----- string
### -max amount of ppl ----- integer
**index on restaurant_id, foreign key

# Reservations - JOIN TABLE
### -id        ----- integer, not null, primary key
### -user_id         -----integer
### -availability_id -----integer
**index on user_id, foreign key
**index on availability_id, foreign key
