# Further functions

The menu on the starting page has Settings, Reset, Import, Export, Info and Help functions. 

The "Settings" page can be reached from some pages of the app. Here you may adapt the look an feel in some aspects to your wishes, e.g. sounds, alerts or left-/right-hand counting page. 

Selecting an own background picture can be achieved by the Gallery App, accessible in the left side menu of the background option (if applicable wipe from the left edge)..

For preparing a new inspection you may use “Reset Data” to reset the inspection-specific meta data and count data. Alternatively you may import the Basic DB from /sdcard/transektcount0.db 

Internally, TransektCount stores the data always in a single, equally named SQlite-DB file in the app’s own storage area. As this file cannot be read or changed directly by the user, exporting the data to files in a user reachable storage area is necessary.

By “Export Basic DB” you may export the DB as empty "Basic DB" which is reasonable, when to take into account changes of the transect structure or new species you may have entered (see "2. Settings"). “Import Basic DB” just reads the file transektcount0.db.

You may import any previously exported TransektCount-DB. This supports monitoring of different transects. To achieve this you may create transect-specific Basic DBs which may be renamed by a file manager into e.g. transektcount1.db, transektcount2.db, etc. (Mind: The db file name must start with the string “transektcount”, otherwise it cannot be imported). 

Exporting the current database (Export DB) writes a copy of the complete DB to/sdcard/transektcount_YYYY-MM-DD_
hhmmss.db. (The file naming scheme is transektcount_date_time.db). For your own purpose you can rename the exported TransektCount DB files within the previously mentioned conventions. 

The function “Export Data -> CSV File” writes the meta data and the counting results into a MS Excel readable .csv-file to /sdcard/transektcount_YYYY-MM-DD_hhmmss.csv. 

Under "App Info" you may find the email address of the author, the history of the app and the license note. 

And “Help” explains the app like the documents of this wiki.

The menu of the “List of Transect Sections” allows you to create new section lists. This function will be used only while creating a transect Basic DB or when there are changes in a transect.

The counting page of a selected section list provides the "Duplicate Section List" function. This function is used while creating a Basic DB, as described under "Set up“. 

The menu of the counting page provides a "Share" function for sending notes using a standard app like SMS or email.

From Android version 5.0.1 on, the counting page is temporarily switched off by the proximity sensor when the phone is pocketed. This saves energy, prohibits unwanted input and recalls the app into its current state immediately. 

IT-affine users may transfer the exported "transektcount_YYYY-MM-DD_hhmmss.db" or “.csv” files to a PC. 

With a free tool like "SQliteBrowser" (sqlitebrowser.org) you may examine the db-file. 

The .csv file may be imported into a spreadsheet (e.g. MS Excel) as a

    - comma-delimited text file with 
    - quotations marks for textfield recognition and 
    - file origin “Unicode UTF-8” 

for further processing. The exported table is optimized for easy transmission of the results into the Monitoring web page. 
