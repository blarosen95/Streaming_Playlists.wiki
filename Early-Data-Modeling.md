## Initial database concept for playlists (includes relationship with mock User table)
[[https://github.com/blarosen95/Streaming_Playlists/blob/WikiContentOnly/EarlyPage1.png|alt=Relational Model Crows Foot Diagram]]

However, the same Visio project includes another data model which will be utilized in keeping a local copy of API-retrieved data handy so that every request need not go to the external API:

[[https://github.com/blarosen95/Streaming_Playlists/blob/WikiContentOnly/EarlyPage2.png|alt=Another Relational Model Crows Foot Diagram]]

## Tying it all together
### Easier to retrieve than to store
My current concept for storing a new playlist with this database model requires careful attention to detail, as many things may occur which need to be anticipated.

For example, a user may decide to select a few episodes in a given season of a given show and, at any point (be it while still on the season, or after navigating back to the season, or even after navigating back to that season of that show), later decide to remove some or all of said episodes.

Given that the current release only allows for a playlist to contain a single show, the following may be less apparent than it eventually will become: As their own components, a given show in a playlist has its own instance of variables and its own instance of the episodes component. This will be kept in mind while implementing the requisite features to enable saving a playlist into the current release. In other words, once a playlist can have multiple shows in it, it won't be too complicated to enhance the saving feature that I am about to create in order to account for saving playlists containing 1 _or more_ shows.