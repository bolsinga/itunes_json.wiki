# Overview
A Backup Database, which has the tags and all the relevant track information **once** for every play has been useful for learning information about the data.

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

The following will create a flat databases for each tag. It is serialized since the query command is updating a single backup database. It will then add the track for each flat database with its associated tag to the backup database above. 

```
tunes query --flat --serialize-database-queries --git-directory <git> "ATTACH DATABASE '/tmp/all.db' AS a; INSERT OR IGNORE INTO a.tracks (tag, itunesid, name, sortname, artist, sortartist, album, sortalbum, tracknumber, trackcount, disccount, discnumber, year, duration, dateadded, compilation, composer, datereleased, comments, playdate, playcount) SELECT ? AS tag, itunesid, name, sortname, artist, sortartist, album, sortalbum, tracknumber, trackcount, disccount, discnumber, year, duration, dateadded, compilation, composer, datereleased, comments, playdate, playcount FROM tracks;"
```