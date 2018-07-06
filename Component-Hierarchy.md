# Functional Component Hierarchy		
		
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


![main page view](https://i.imgur.com/TCEpsrU.png)

![containers](https://i.imgur.com/o1XodAO.png)

# results page
### results container
state: location, cuisine, time, date, ppl

![Search view](https://i.imgur.com/p0fmn4o.png)


# restaurant view

![Restaurant View](https://i.imgur.com/Khp1YYr.png)
 