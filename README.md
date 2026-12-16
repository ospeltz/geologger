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

