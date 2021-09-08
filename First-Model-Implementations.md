## Postgres Leads The Way
Added to a newly created Postgres DB was a schema named modeling.
The Playlist-related entities were then manually created in the modeling schema, along with foreign keys and indexing.
A need for an additional table, LU_PrivacyLevel, presented itself, and was therefore created to allow for future Lookup needs against PrivacyLevel values.
All of which resulted in the following UML of the modeling schema:
[[https://github.com/blarosen95/Streaming_Playlists/blob/WikiContentOnly/Postgres Modeling First UML.PNG|alt=UML Diagram of initial Postgres]]

## Bringing in our second facet of the original modeling work
[[https://github.com/blarosen95/Streaming_Playlists/blob/WikiContentOnly/UMLWithShowsUnassociated.png|alt=UML Diagram of intermediate phase in standing up Postgres schema]]