Work in progress.

    import json
    import gspread
    
    from oauth2client.client import SignedJwtAssertionCredentials
    
    json_key = json.load(open('C:/Users/Josh/Documents/Code for NRV/'
                              'NRV_Parks_and_Trails_23d07000bfae.json'))
    scope = ['https://spreadsheets.google.com/feeds']
    
    credentials = SignedJwtAssertionCredentials(json_key['client_email'],
                                                json_key['private_key'],scope)
    gc = gspread.authorize(credentials)
    wks = gc.open("NRV Parks List").sheet1
    
    valuesCol01 = wks.col_values(1)
    nParks = len(valuesCol01)-1
    #for i in range(1,len(valuesCol01)):
    #    valuesCol01[i] = int(valuesCol01[i])
    
    for i in range(nParks):
        currentRow = wks.row_values(8)
    
    parkData = {
        "id": 123,
        "name": "The Park Name",
        "alt_names": [
            "Another Name for the Park", "A Park by Any Other Name"
        ],
        "location": {
            "lat": 37.2534,
            "lng": -82.1234
        },
        "address": "1234 Park Rd",
        "city": "Blacksburg",
        "state": "VA",
        "zip": "24060",
        "description": "Long field description about the park",
        "contact": {
            "phone": 1234567890,
            "fax": 9087654321,
            "email": "yogi.bear@park.gov"
            "address": {}
        }
        "steward": {
            "organization": "Blacksburg Parks and Rec",
            "url": "http://bb_park&rec.gov/changeme",
            "contact": {
                "phone": 1234567890,
                "fax": 9087654321,
                "email": "ranger.smith@park.gov"
            }
        },
        "url": "http://blacksburg.gov/TheParkName.html",
        "hours": {
    
        },
        "fees": {
    
        },
        "amenities": [
            {
                "type": "swing",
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
                "type": "parking",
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