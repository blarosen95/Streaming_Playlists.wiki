### Lots of SQL
`create or replace function modeling.serial_to_playlistshows(playlist_id integer, show_name character varying) returns integer
	language plpgsql
as $$
declare
    show_id int;
begin
    INSERT
    INTO "Playlist_Shows" ("PlaylistID", "ShowName")
    VALUES (playlist_id, show_name)
    RETURNING "PlaylistShowID" INTO show_id;
    RETURN show_id;
end;
$$;

alter function modeling.serial_to_playlistshows(integer, varchar) owner to "playRoot";

create or replace function modeling.serial_to_playlistseasons(show_id integer, season_number character varying) returns void
	language plpgsql
as $$
begin
    INSERT
    INTO "Playlist_Seasons" ("PlaylistShowID", "SeasonNumber")
    VALUES (show_id, season_number::int);
end;
$$;

alter function modeling.serial_to_playlistseasons(integer, varchar) owner to "playRoot";

create or replace function modeling.insert_triggerjason_into_db(jason_playlist_id integer) returns void
	language plpgsql
as $$
declare
    episodes_r    record;
    shows_r       record;
    seasons_r     record;
    playlist_name varchar;
    show_name     varchar;
    playlist_id   int;
    creator_id    int;
    privacyLevel  int;
    show_id       int;
begin

    playlist_name :=
            (SELECT "PlaylistSerial" ->> 'playlist_title'
             FROM "Playlists_Jason"
             WHERE "PlaylistID" = jason_playlist_id);

    show_name :=
            (SELECT "PlaylistSerial" ->> 'show_name' FROM "Playlists_Jason" WHERE "PlaylistID" = jason_playlist_id);

    creator_id := (SELECT "CreatedBy" FROM "Playlists_Jason" WHERE "PlaylistID" = jason_playlist_id);

    privacyLevel := (SELECT "PrivacyLevel" FROM "Playlists_Jason" WHERE "PlaylistID" = jason_playlist_id);

    raise notice 'INSERTING INTO Playlists USING playlist_name: %', playlist_name;
    playlist_id := (SELECT serial_to_new_playlist(creator_id, privacyLevel, playlist_name));

    -- TODO: Loop over show names (even though there's just one here as the app only implements a single show feature level right now)
    for shows_r in (SELECT "PlaylistSerial" ->> 'show_name' AS show_name
                    FROM "Playlists_Jason"
                    WHERE "PlaylistID" = jason_playlist_id)
        loop
            raise notice 'INSERTING show_name: % INTO PlaylistShows', shows_r.show_name;
            show_id := (SELECT serial_to_playlistshows(playlist_id, show_name));

        end loop;

    raise notice 'Now we loop our distinct Seasons...';

    -- TODO: the following seasons_r loop needs to remain distinct on seasonNumber but first on Show (aka ensure this is only able to query the current Show loop's iteration's numbers)
    for seasons_r in (SELECT DISTINCT seasons_key.item_object ->> 'seasonNumber' as season_number
                      FROM (SELECT arr.position, arr.item_object
                            FROM (SELECT arr.position, arr.item_object
                                  FROM modeling."Playlists_Jason",
                                       jsonb_array_elements(
                                               (SELECT "PlaylistSerial" ->> 'Seasons'
                                                FROM "Playlists_Jason"
                                                WHERE "PlaylistID" = jason_playlist_id)::jsonb
                                           )
                                           with ordinality arr(item_object, position)
                                  WHERE "PlaylistID" = jason_playlist_id
                                 ) AS objects_key,
                                 jsonb_array_elements(objects_key.item_object) with ordinality arr(item_object, position)) AS seasons_key
                      ORDER BY season_number ASC) -- Not redundant, we end up with DESC otherwise
        loop
        --                 raise notice '%', seasons_r;
--             raise notice 'Now For looping on Episodes of Season #%', seasons_r;
            raise notice 'INSERTING Season #% INTO PlaylistSeasons', seasons_r;
--             SELECT serial_to_playlistseasons(show_id, seasons_r.season_number);
            PERFORM serial_to_playlistseasons(show_id, seasons_r.season_number);

            for episodes_r in (SELECT seasons_key.item_object ->> 'Title'        as title,
                                      seasons_key.item_object ->> 'Released'     as released,
                                      seasons_key.item_object ->> 'Episode'      as episode_number,
                                      seasons_key.item_object ->> 'imdbRating'   as rating,
                                      seasons_key.item_object ->> 'imdbID'       as imdbId,
                                      seasons_key.item_object ->> 'seasonNumber' as season_number
                               FROM (SELECT arr.position, arr.item_object
                                     FROM (SELECT arr.position, arr.item_object
                                           FROM modeling."Playlists_Jason",
                                                jsonb_array_elements(
                                                        (SELECT "PlaylistSerial" ->> 'Seasons'
                                                         FROM "Playlists_Jason"
                                                         WHERE "PlaylistID" = jason_playlist_id)::jsonb
                                                    )
                                                    WITH ORDINALITY arr(item_object, position)
                                           WHERE "PlaylistID" = jason_playlist_id) AS objects_key,
                                          jsonb_array_elements(objects_key.item_object) WITH ORDINALITY arr(item_object, position)) AS seasons_key
                               WHERE seasons_key.item_object ->> 'seasonNumber' = seasons_r.season_number
            )
                loop
                    --                     raise notice '%', episodes_r;
                    raise notice 'INSERTING EPISODE ROW % INTO PlaylistEpisodes', episodes_r;
--                     SELECT serial_to_playlistepisodes(episodes_r.title, episodes_r.released, episodes_r.episode_number,
                    PERFORM serial_to_playlistepisodes(episodes_r.title, episodes_r.released, episodes_r.episode_number,
                                                       episodes_r.rating, episodes_r.imdbId,
                                                       episodes_r.season_number::int,
                                                       show_id);

                end loop;
        end loop;
end ;
$$;

alter function modeling.insert_triggerjason_into_db(integer) owner to "playRoot";

create or replace function modeling.serial_to_new_playlist(created_by integer, privacy_level integer, playlist_name character varying) returns integer
	language plpgsql
as $$
declare
    playlist_id int;
begin
    INSERT
    INTO "Playlists" ("CreatedBy", "CreatedOn", "PrivacyLevel", "PlaylistName")
    VALUES (created_by, NOW(), privacy_level, playlist_name)
    RETURNING "PlaylistID" into playlist_id;
    return playlist_id;
end;
$$;

alter function modeling.serial_to_new_playlist(integer, integer, varchar) owner to "playRoot";

create or replace function modeling.serial_to_playlistepisodes(episode_title character varying, episode_released character varying, episode_num character varying, episode_rating character varying, imdb_id character varying, season_number integer, show_id integer) returns void
	language plpgsql
as $$
begin
    WITH season_key AS (
        SELECT "PlaylistSeasonID" AS season_id
        FROM "Playlist_Seasons"
        WHERE "SeasonNumber" = season_number
          AND "PlaylistShowID" = show_id
    )

    INSERT
    INTO "Playlist_Episodes" ("PlaylistSeasonID", "Title", "Released", "EpisodeNumber", "IMDBRating", imdbid)
    VALUES ((SELECT season_id FROM season_key), episode_title, episode_released::date, episode_num::int, episode_rating,
            imdb_id);
end;
$$;

alter function modeling.serial_to_playlistepisodes(varchar, varchar, varchar, varchar, varchar, integer, integer) owner to "playRoot";

`

### TL;DR
These 5 routines allow for de-serialization of JSON output I grabbed directly from the application and subsequent insertion into usable tables in my current PostgreSQL database. However, there must first be an insertion into a "playlists_jason" table by hand or by the application itself. In order to utilize these 5 routines effectively, I will need to write out my trigger next.