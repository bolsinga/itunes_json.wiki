# Overview
A Flat Database, which has the tags and all the relevant track information **once** for every play has been useful for learning information about the data.
## Schema
```
CREATE TABLE tracks (
        id INTEGER PRIMARY KEY,
        tag TEXT NOT NULL,
        itunesid TEXT NOT NULL,
        name TEXT NOT NULL,
        sortname TEXT NOT NULL DEFAULT '',
        artist TEXT NOT NULL,
        sortartist TEXT NOT NULL DEFAULT '',
        album TEXT NOT NULL,
        sortalbum TEXT NOT NULL DEFAULT '',
        tracknumber INTEGER NOT NULL,
        trackcount INTEGER NOT NULL,
        disccount INTEGER NOT NULL,
        discnumber INTEGER NOT NULL,
        year INTEGER NOT NULL,
        duration INTEGER NOT NULL,
        dateadded TEXT NOT NULL,
        compilation INTEGER NOT NULL,
        composer TEXT NOT NULL DEFAULT '',
        datereleased TEXT NOT NULL DEFAULT '',
        comments TEXT NOT NULL DEFAULT '',
        playdate TEXT NOT NULL,
        playcount INTEGER NOT NULL,
        UNIQUE(itunesid, name, sortname, artist, sortartist, album, sortalbum, tracknumber, trackcount, disccount, discnumber, year, duration, dateadded, compilation, composer, datereleased, comments, playdate, playcount)
);
```

## Command

The following will create flat databases for each tag. It will then add the track for each flat database with its associated tag to the database with the schema above. 

Need to improve the naming; they are both considered "flat databases", but they have different schema.

```
tunes query --flat --serialize-database-queries --git-directory <git> "ATTACH DATABASE '/tmp/all.db' AS a; INSERT OR IGNORE INTO a.tracks (tag, itunesid, name, sortname, artist, sortartist, album, sortalbum, tracknumber, trackcount, disccount, discnumber, year, duration, dateadded, compilation, composer, datereleased, comments, playdate, playcount) SELECT ? AS tag, itunesid, name, sortname, artist, sortartist, album, sortalbum, tracknumber, trackcount, disccount, discnumber, year, duration, dateadded, compilation, composer, datereleased, comments, playdate, playcount FROM tracks;"
```