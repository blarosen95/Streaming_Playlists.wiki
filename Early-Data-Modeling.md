## Initial database concept for playlists (includes relationship with mock User table)
[[https://github.com/blarosen95/Streaming_Playlists/blob/WikiContentOnly/EarlyPage1.png|alt=Relational Model Crows Foot Diagram]]

However, the same Visio project includes another data model which will be utilized in keeping a local copy of API-retrieved data handy so that every request need not go to the external API:

[[https://github.com/blarosen95/Streaming_Playlists/blob/WikiContentOnly/EarlyPage2.png|alt=Another Relational Model Crows Foot Diagram]]

## Tying it all together
### Easier to retrieve than to store
My current concept for storing a new playlist with this database model requires careful attention to detail, as many things may occur which need to be anticipated.

For example, a user may decide to select a few episodes in a given season of a given show and, at any point (be it while still on the season, or after navigating back to the season, or even after navigating back to that season of that show), later decide to remove some or all of said episodes.

Given that the current release only allows for a playlist to contain a single show, the following may be less apparent than it eventually will become: As their own components, a given show in a playlist has its own instance of variables and its own instance of the episodes component. This will be kept in mind while implementing the requisite features to enable saving a playlist into the current release. In other words, once a playlist can have multiple shows in it, it won't be too complicated to enhance the saving feature that I am about to create in order to account for saving playlists containing 1 _or more_ shows.

With that all out of the way, let's lay out how a given show in a playlist can be carefully tracked while the user is still creating a new playlist. When a user locks in their show name and Episodes.js is called and rendered, the application becomes aware of the total number of seasons per the API's response. Given the number of seasons for the current show's instance of the Episodes component, instantiate an object in the Episodes instance (which allows for the user to wipe their selections if they decide to change that show name value through unlocking the field). This object, I'll pretend it is JSON for now, will be instantiated with a number of key-value pairs equal to the value from totalSeasons (13 seasons for a show means 13 pairs in the outer-most of the JSON object). Each of these outer-most pairs will be keyed along the lines of "Season-X". Each of these outer-most keys will hold nested values defining the exact values they hold in the API's (and eventually the local DB copy thereof) response for that season number of that show. However, they will also contain an additional value for each episode indicating whether or not the user has selected the episode (false by default, naturally).

### A Pivotal Moment
The current approach to querying seasons and rendering their lists of episodes to the user is to do so with season 1 by default when the user locks in the show name, and then to re-query the API when the user selects a different season beyond the first one.
While I'm sure there's a solution which can maintain this approach while still tracking selected episodes amongst the seasons, it is inherently over-convoluted and there undeniably exists a more reasonable argument for replacing this approach with one that utilizes the tracking object.

As such, the new behavior when locking in a show name will be to query the first season, store it in the JSON object, along with storing the totalSeasons value into state. Then, query all remaining seasons, appending each to the JSON object. 
Now, when the user changes among seasons, the list of episodes is to be fetched from this internal JSON object instead of querying the API/db again.

When a user selects an episode (by checking the given checkbox), the JSON object will need to have the relevant episode's isSelected value updated to True. Likewise, when a user disables a checkbox, the episode must be identified within the JSON object and its isSelected value must be set to False.

With this in mind, the creation of each episode checkbox w/ label must be done so that isSelected is passed as a prop for setting the input's "checked" attribute with the isSelected prop value.