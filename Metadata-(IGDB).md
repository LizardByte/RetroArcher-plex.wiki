### Metadata Source
Metadata for the games is pulled from [IGDB](https://www.igdb.com). Anyone can contribute and help make metadata better on their site.

### Matching
RetroArcher attempts to match games based on the rom file name, stripping off any version information. Using [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance) to compare the rom file name to the game name on IGDB the matches are sorted and the highest scored match will get selected automatically during initial adding or when doing an `Auto Match`. If the highest score is below `70%` it will not automatically match and you must manual match.

### Manual Matching / Fix Match
Manual matching is very easy. Once you click `match` (or `fix match`), Plex will begin searching using the RetroArcher agent. After a couple of seconds you should have a list of results. If the game you are trying to match is listed in the results you may select it from the list.

In some cases the rom file name may be significantly different than the actual game name. In these cases you may wish to select `Search Options` and manually fill out the `Title`. Currently there is no benefit to entering the `Year` or `Language`. After you enter the `Title`, click `Search`. If the game you are trying to match is listed in the results you may select it from the list.

### Properties
| IGDB                              | Plex                    | Notes            |
| --------------------------------- | ----------------------- | ---------------- |
| characters.gender                 | role.role               |                  |
| characters.mug_shot.url           | role.photo              |                  |
| characters.name                   | role.name               |                  |
| characters.species                | role.role               |                  |
| game.age_ratings                  | content_rating          |                  |
| game.age_ratings                  | content_age_rating      |                  |
| game.aggregated_rating            | rating                  |                  |
| game.artworks                     | art                     |                  |
| game.collection                   | collections             |                  |
| game.cover                        | posters                 |                  |
| game.franchises                   | collections             |                  |
| game.game_modes                   | genres                  |                  |
| game.genres                       | genres                  |                  |
| game.involved_companies.developer | studio                  |                  |
| game.first_release_date           | originally_available_at | secondary option |
| game.multiplayer_modes            | genres                  |                  |
| game.name                         | title                   |                  |
| game.player_perspectives          | genres                  |                  |
| game.rating                       | audience_rating         |                  |
| game.release_dates.date           | originally_available_at |                  |
| game.release_dates.y              | year                    |                  |
| game.screenshots                  | art                     |                  |
| game.summary                      | summary                 |                  |
| game.videos                       | extras                  |                  |

### Issues with IGDB data
* IGDB prefers covers in a 3:4 aspect ratio, while Plex uses a ratio of 2:3 for movie posters.
* IGDB refuses to add a field for known rom names (or hash values), this makes auto matching impossible to work 100% of the time.
* Some character images on IGDB may be a PNG with a transparent background. In some Plex clients (Web) this will display fine; however in other clients (Android), you may see the default Plex image behind the character photo.
* IGDB has voice actors in their database but has not opened up this end point to the API. This would be a nice alternative option for Plex roles.
* IGDB has reviews but has closed this end point in the API. It is possible to scrape the information from their site, but out of respect for them we have decided not to do so.