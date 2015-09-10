Work in progress.

    import json    # Import JSON library
    import gspread # Import gspread library
    
    #%%
    # Import credentials obtained from key generator
    from oauth2client.client import SignedJwtAssertionCredentials
    
    json_key = json.load(open('C:/Users/Josh/Documents/Code for NRV/'
                              'NRV_Parks_and_Trails_23d07000bfae.json'))
    scope = ['https://spreadsheets.google.com/feeds']
    
    credentials = SignedJwtAssertionCredentials(json_key['client_email'],
                                                json_key['private_key'],scope)
    gc = gspread.authorize(credentials)
    wks = gc.open("NRV Parks List").sheet1
    
    #%%
    valuesCol01 = wks.col_values(1) # Use col_values to get data from nth column
    valuesRow01 = wks.row_values(1) # Use row_values to get data from mth row
    nParks = len(valuesCol01)-1    # Number of parks, exclude header row
    cols = len(wks.row_values(1)) # Get length of header row for comparison later
    
    rowData = [] # Initialize list of row data
    rowLen = []  # Initialize list of row lengths
    
    # Grab each row from s/sheet (start from 1 since row 0 returns empty element):
    for i in range(1,nParks+2):
        if len(wks.row_values(i)) == cols:
            rowData.append(wks.row_values(i))
        else:
            nLess = cols - len(wks.row_values(i))
            kRow = wks.row_values(i)
            for n in range(nLess):
                kRow.append([])
            rowData.append(kRow)

    #%%
    for i in range(1,nParks+1):
        iRow = rowData[i]
        parkID = int(float(iRow[0])) # Return an integer ID no.
        if iRow[2] != []:            # If the list element is not empty...
            altNames = iRow[2].strip().split(',') # Parse the alternate names
        if iRow[5] != []:
            addressList = iRow[5].strip().split(';') # Parse the address
            cityStateZip = addressList[1].strip().split(',') # Split c/s/z
            stateZip = cityStateZip[1].strip().split(' ')    # Split s/z
        if iRow[6] != []:
            latlon = iRow[6].strip().split(',') # Split the lat/long entry
        if iRow[8] != []:
            amenities = iRow[8].strip().split(',') # Split the amenities entries
        parkData = {}
        parkData['ID'] = parkID
        parkData['Name'] = iRow[1]
        parkData['Alt Names'] = altNames
        parkData['Description'] = iRow[3]
        parkData['Steward'] = iRow[4]
        parkData['Address'] = addressList[0]
        parkData['City'] = cityStateZip[0]
        parkData['State'] = stateZip[0]
        parkData['Zip'] = stateZip[1]
        parkData['Location'] = {}
        parkData['Location']['lat'] = float(latlon[0])
        parkData['Location']['lon'] = float(latlon[1])
        parkData['URL'] = iRow[7]
        parkData['Amenities and Activities'] = amenities
        parkData['Hours'] = iRow[9]
        parkData['Cost'] = iRow[10]
    # Save parkData as a JSON file ?????:
    with open('JSONSchema.txt','w') as outFile:
        json.dump(parkData,outFile)