# Functional Component Heirarchy		
		
* root		
    * app		
        * nav bar		
        * request form		
        * main page
        * results page		
        * footers		
		
# navbar		
## components:		
### session buttons container + Session buttons	
state: session
		
### location dropdown container + location dropdown	
state: location
		
		
# request form		
## components:		
### Resrvation dropdowns container + date dropdowns + time dropdowns + ppl dropdowns
state: date, time, ppl
### search form container + search form	
state: search
		
# main page		
### recommendation container + recommendations 	
state: recommendations
### reservations container + reservations
state: location
### cusines container + cuisines 	
state: location


![main page view](https://imgur.com/a/RZF4HoQ.png)

![containers](https://imgur.com/a/fOIn5T3)

# results page
### results container
state: location, cuisine, time, date, ppl

![Search view](https://imgur.com/a/YVOS9Un)


# restaurant view

![Restaurant View](https://imgur.com/a/dpcm3CI)
 