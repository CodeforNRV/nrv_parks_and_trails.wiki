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