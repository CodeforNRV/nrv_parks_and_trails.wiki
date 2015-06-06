A first stab:
```javascript
{
	"id": 123,
	"name": "The Park Name",
	"altNames": [
		"Another Name for the Park", "A Park by Any Other Name"
	],
	"loc": {
		"lat": 37.2534,
		"lng": -82.1234
	},
	"address": "1234 Park Rd",
	"city": "Blacksburg",
	"state": "VA",
	"zip": "24060",
	"description": "Long field description about the park",
	"organization": "Blacksburg Parks and Rec",
	"url": "http://blacksburg.gov/TheParkName.html",
	"hours": {
		
	},
	"fees": {
	
	},
	"amenities": [
		{
			"type": "Swings",
			"locations": [{
				"lat": 12.1234,
				"lng": -12.1234
			},],
			"hours":{
			},
			"fees": {
			},
			"reservations": {
				"available": "Yes",
				"required": "No",
				"reservationUrl": ,
			}
		},{
			"type": "Parking",
			"locations": [{
				"lat": 12.1235,
				"lng": -12.1235
			},{
				"lat": 12.1236,
				"lng": -12.1236
			}]
		}
	]
}
```