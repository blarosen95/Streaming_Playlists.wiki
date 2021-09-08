## Postgres Leads The Way
Added to a newly created Postgres DB was a schema named modeling.
The Playlist-related entities were then manually created in the modeling schema, along with foreign keys and indexing.
A need for an additional table, LU_PrivacyLevel, presented itself, and was therefore created to allow for future Lookup needs against PrivacyLevel values.
All of which resulted in the following UML of the modeling schema:
[[https://github.com/blarosen95/Streaming_Playlists/blob/WikiContentOnly/Postgres Modeling First UML.PNG|alt=UML Diagram of initial Postgres]]

### Bringing in our second facet of the original modeling work
[[https://github.com/blarosen95/Streaming_Playlists/blob/WikiContentOnly/UMLWithShowsUnassociated.png|alt=UML Diagram of intermediate phase in standing up Postgres schema]]

### Routines and Triggers
Populating the Shows table is best done on its own in a procedure that we can either trigger at the DB layer or call in the application layer.
It's dumb but the varchar of ShowName in Shows should probably become unique. It's annoying from a design perspective, as there exists shows with identical names. However, user's currently have no functionality in show name selection to distinguish among different, identically named, shows when creating a playlist; it merely gives what the API tells to give.
As such, the ShowName column in Shows table is now modified as Unique, but it's not the primary key in any sense.
The bones of a routine helper are now in place but I will abstain from building out the true procedure until after I have the application inserting into my database as was done by hand for the above images' entries (as is shown, transposed, below in a quick select with joins statement).
[[https://github.com/blarosen95/Streaming_Playlists/blob/WikiContentOnly/PostgresSelectJoinedUp.PNG|alt=Transposed Table Result from Selecting and Joining manually inserted Playlist record from JSON Serial by hand and eye]]