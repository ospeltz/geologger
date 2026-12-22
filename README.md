# geologger

This is a simple web app designed for iPhones and mobile that allows the user log arbitrary data with attached time and geolocation information. 

## Set up

- On safari, or preferred web browser, go to Share options, then "Add to home screen"  
    - this will install the files of the app to your phone and allow it to work offline. 
- When prompted for location access, grant it, this allows the app to use the phones location to log the information. 
- If prompted for access to local storage, allow that as well. This allows the data the user creates to be stored in the IndexedDB of the browser
- The app allows for exports of user created data to geoJSON and csv out of the box
- If you wish to connect the app to a [supabase](https://supabase.com/) database online so that data can be stored easily in the cloud, this is possible
    - First create a free account at supabase
    - Create an org and a project where you want your data to live
    - The app expects a table already created called `records`, this can be created with the following SQL
    ```
    create table public.records (
    uid uuid not null,
    ts timestamp with time zone not null,
    form text not null,
    lat double precision not null,
    lon double precision not null,
    acc real null,
    alt real null,
    data jsonb not null default '{}'::jsonb,
    user_id uuid null default auth.uid (),
    constraint records1_pkey primary key (uid)
    ) TABLESPACE pg_default;
    ```
    - On geologger, on the 'Export' tab, click 'Connect supabase db' and fill in the requested information
        - the url should look like `https://[your project id].supabase.co` where your project ID can be found in supabase under 'Project Settings > General' on supabase
        - the publishable key can be found on 'Project Settings > API keys'
            - *DO NOT USE YOUR SECRET KEY THAT STARTS WITH `sb_secret_blahblahblah`*
        - On supabase, under 'Authentication > Users' create a username and password for yourself, and use this to sign in on geologger
        - Once all of this information is supplied, click 'Sign In' and a success message should pop up

## Usage
### Log
This is the main function of the app. User defined fields will appear here for the user to enter their data to be logged when pressing the log button. 
- The active form can be changed with the dropdown in the header. Multiple forms can be created with their own distinct fields
- The bar at the top displays the current accuracy of the GPS reading, its freshness, and the user's speed in MPH
- If selected on the Fields tab, a clock will also be displayed above the user defined fields

### Points
This tab shows points recorded by the user saved locally to the phone. *This does NOT reflect data that may be in a linked database*
- The form dropdown at the top filters which points are showing, only points for the active form are shown
- The user can delete recorded points
    - If a database is linked, this delete is pushed to the database immediately
- The user can edit recorded points
    - The editing allows the user to add, alter or delete any custom field.
    - A edit is not pushed to a linked database until the user syncs (on the Export tab)
### Fields
This is where the user defines their custom fields.
- At the top are Form level controls. The user can rename the current form, delete the current form, or create a new one
- The user can toggle for each form whether to display a clock on the Log tab
- Below are the field controls
    - The user can add new fields with 'Add field', change the order of the fields with 'Move up' and 'Move down' or delete the fields
    - Fields should have a descriptive label that does not contain special character
    - Each field has a toggle that indicates if its value should be kept after logging. If unchecked, the field will reset to its default value after the Log button is pressed on the Log tab. If checked, whatever user enter value will be retained after each log
    - Fields can be counters, dropdowns, radio buttons, checkboxes, numbers, short text or long text
        - counters behave like a ticker, saving an integer
        - dropdowns can have null values (indicated by '-'). The values will be strings and can not contain commas
        - radio buttons can not be null, and can also not contain commas
        - checkboxes are true false
- Below is a toggle for auto log locations
    - If selected, the user can define geofences in which the app will automatically log data
    - If selected, the user should define the interval in seconds at which the app should check if the users location falls into the defined geofences
    - The user defined geofences have:
        - a name, which gets logged with any triggered logs
        - a center, defined by degree latitude and longitude
        - a radius, in miles, around the center in which the log should be triggered
        - if desired the user can define other values to make the triggering of logs more specific. If these are left blank, they will not impact the triggering
            - The user can set a minimum or maximum speed (in mph) that the GPS data can be detecting in order to trigger the log
            - The user can define a heading (0 to 360, 0 being North, 180 being South) that the GPS must be detecting in order to log
                - If setting a heading the user should also define a tolerance. Headings within the desired heading +/- this tolerance will be accepted
### Export
This tab can be used to get your data into other formats and locations.
- The 'Connect supabase db' button is covered in the Setup section
- If connected to a db 'Sync to supabase db' will push any new points or edits to existing points to the database, of all forms
- 'Alter supabase connection' can be used to change the database connection, refresh the connection if it has become stale, or sign out of the connection
- 'Export CSV' will export all points of all forms to a csv file, this can be saved locally on the phone, or emailed
- 'Export GeoJSON' works similarly but with a geoJSON file
- 'Back up forms' will create a backup file of the users created forms. This will encode all the custom fields, the geofences and their behavior. It will *NOT* save the points along with it
- 'Restore forms from backup' will take the file created by the previous function and restore the forms to memory
- 'Delete all points' will delete all points saved locally. This will *not* touch any points saved in a connected database 
