[Good Documentation](https://www.sqlitetutorial.net/)

`SELECT DISTINCT album FROM tracks WHERE artist='The Flaming Lips' ORDER BY album;`

`ORDER BY sortname`
`SELECT * FROM artists ORDER BY IIF(sortname='', name, sortname);`

These are the added artists.
`SELECT name, sortname FROM main.artists WHERE name NOT IN (SELECT name FROM backup.artists);`

Insert the artists in the newer db into the older backup db:
`~/Applications/iTunesJson.app/Contents/MacOS/iTunesJson query --lax-plays --git-directory ~/backups/itunes_backups "ATTACH DATABASE '/Users/bolsinga/backups/itunes_db/itunes.db' AS backup; INSERT INTO backup.artists (name, sortname) SELECT name, sortname FROM main.artists WHERE (name, sortname) NOT IN (SELECT name, sortname FROM backup.artists);"`

Insert the albums in the newer into the older
`INSERT INTO backup.albums (name, sortname, trackcount, disccount, discnumber, compilation) SELECT name, sortname, trackcount, disccount, discnumber, compilation FROM main.albums WHERE (name, sortname, trackcount, disccount, discnumber, compilation) NOT IN (SELECT name, sortname, trackcount, disccount, discnumber, compilation FROM backup.albums);`

Tag as a variable
`WITH tag AS (SELECT 'iTunes-V26-2025-01-25' as tag) SELECT t.tag, * FROM tracks LEFT JOIN tag t WHERE album LIKE '%Chairman%';`

New View
`CREATE VIEW media AS SELECT s.itunesid AS itunesid, s.name AS name, s.sortname AS sortname, ar.name AS artist, ar.sortname AS sortartist, s.tracknumber AS tracknumber, s.composer AS composer, s.year AS year, s.duration AS duration, s.dateadded AS dateadded, s.datereleased AS datereleased, s.comments AS comments, al.name AS album, al.sortname AS sortalbum, al.trackcount AS trackcount, al.disccount AS discount, al.discnumber AS discnumber, al.compilation AS compilation, p.date AS playdate, p.delta AS delta FROM songs s LEFT JOIN artists ar ON s.artistid=ar.id LEFT JOIN albums al ON s.albumid=al.id LEFT JOIN plays p ON s.id=p.songid`

Make a query -> TrackCorrection tool???

Duplicate Durations for Same itunesid

`SELECT COUNT(d) AS d, id, name FROM (SELECT DISTINCT duration AS d, itunesid as id, name FROM tracks) GROUP BY id ORDER BY d;`

itunesid with > 1 duration value
`SELECT COUNT(duration), itunesid, name FROM (SELECT DISTINCT duration, itunesid, name FROM tracks) GROUP BY itunesid HAVING COUNT(duration) > 1 ORDER BY COUNT(duration);`

tracks with more than one duration value that is a difference of more than 1 second:

`SELECT COUNT(duration) c, MAX(duration) max, MIN(duration) min, ABS(MAX(duration) - MIN(duration)) diff, itunesid, name, artist FROM (SELECT DISTINCT duration, itunesid, name, artist FROM tracks) GROUP BY itunesid HAVING c > 1 AND diff >= 1000 ORDER BY c;`

`SELECT COUNT(duration) c, MAX(duration) maxms, MIN(duration) minms, ABS(MAX(duration) - MIN(duration)) diffms, MAX(MOD(duration / 1000.0 / 60, 60)) maxminutes, MIN(MOD(duration, / 1000.0 / 60, 60)) minminutes, itunesid, name, artist FROM (SELECT DISTINCT duration, itunesid, name, artist FROM tracks) GROUP BY itunesid HAVING c > 1 AND diffms >= 1000 ORDER BY c;`

`SELECT COUNT(duration) c, MAX(duration / 1000 / 60) maxminutes, MAX(MOD(ROUND(duration / 1000.0), 60)) maxseconds, MIN(duration / 1000 / 60) minminutes, MIN(MOD(ROUND(duration / 1000.0), 60)) minseconds, itunesid, name, artist FROM (SELECT DISTINCT duration, itunesid, name, artist FROM tracks) GROUP BY itunesid HAVING c > 1 AND maxminutes - minminutes > 1 OR maxseconds - minseconds > 1 ORDER BY c;`

LOOKS FOR THOSE > half second duration difference, as this may mean the visual time 4:01 vs 4:02 changes. However, the minimum minute isn’t rounding UP?

`SELECT COUNT(duration) c, MAX(duration) maxms, MIN(duration) minms, ABS(MAX(duration) - MIN(duration)) diffms, MAX(duration / 1000 / 60) maxminutes, MAX(MOD(ROUND(duration / 1000.0), 60)) maxseconds, MIN(duration / 1000 / 60) minminutes, MIN(MOD(ROUND(duration / 1000.0), 60)) minseconds, itunesid, name, artist FROM (SELECT DISTINCT duration, itunesid, name, artist FROM tracks) GROUP BY itunesid HAVING c > 1 AND diffms >= 500 ORDER BY c;`

`echo "WITH trackSeconds AS (SELECT ROUND(duration / 1000.0) AS seconds, itunesid, name, artist FROM tracks) SELECT COUNT(seconds) c, MAX(seconds) max, MIN(seconds) min, itunesid, name, artist FROM (SELECT DISTINCT seconds, itunesid, name, artist FROM trackSeconds) GROUP by itunesid HAVING c > 1 AND max-min > 1 ORDER BY c;" | sqlite3 -header /tmp/all.db`

CLOSER: it’s the duration, tag, itunesid for tracks with > 1 duration value. Need to distill this into the 1st tag seen for each duration.

`echo "SELECT DISTINCT itunesid, tag, duration FROM tracks WHERE itunesid IN (SELECT itunesid FROM (SELECT DISTINCT duration, itunesid FROM tracks) GROUP BY itunesid HAVING COUNT(duration) > 1) ORDER BY itunesid, tag;" | sqlite3 -header /tmp/all.db`

This is duration, first tag, itunesid followed by new duration, its tag, itunesid etc
`echo "WITH durations AS (SELECT duration, tag, itunesid FROM (SELECT DISTINCT duration, tag, itunesid FROM tracks WHERE itunesid IN (SELECT itunesid FROM (SELECT DISTINCT duration, itunesid FROM tracks) GROUP BY itunesid HAVING COUNT(duration) > 1)) ) SELECT duration, MIN(tag), itunesid FROM durations GROUP BY duration" | sqlite3 -header /tmp/all.db`

Find songs whose persistentID changes:

`WITH durations AS (SELECT duration, tag, itunesid FROM (SELECT DISTINCT duration, tag, itunesid FROM tracks WHERE itunesid IN (SELECT itunesid FROM (SELECT DISTINCT duration, itunesid FROM tracks) GROUP BY itunesid HAVING COUNT(duration) > 1)) ) SELECT DISTINCT * FROM tracks WHERE itunesid IN (SELECT itunesid FROM (SELECT duration, MIN(tag), itunesid FROM durations GROUP BY duration));`
`- [ ] Hey Ya!|OutKast`
`- [ ] All That Jazz/Happy Death Men (Non-Album Track)|The Flaming Lips`
`- [ ] Jets (Cupid's Kiss Vs. the Psyche of Death) [2-Track Demo]|The Flaming Lips`
`- [ ] It Was a Very Good Year|The Flaming Lips`

`sqlite> .separator , ,`
`sqlite> WITH itunesids AS (SELECT DISTINCT itunesid FROM tracks WHERE name='All That Jazz/Happy Death Men (Non-Album Track)' ORDER BY tag DESC) SELECT itunesid AS b, (SELECT * FROM itunesids LIMIT 1) AS g FROM itunesids WHERE b!=g;`

More Weird: Wild Loneliness “Single” tracks change album across time. Sigh.
SELECT DISTINCT itunesid, album FROM tracks WHERE itunesid in (SELECT itunesid FROM (SELECT DISTINCT album, itunesid FROM tracks) GROUP BY itunesid HAVING COUNT(album) > 1);

sqlite> SELECT * FROM tracks WHERE itunesid='258569286998035202';
sqlite> SELECT * FROM tracks WHERE itunesid='9826360997938393386';

2/6/2025:

Duplicate names for same itunesid: Finds Ethiopian songs. Perhaps different encoding despite rendering the same?
`SELECT DISTINCT itunesid, name FROM tracks WHERE itunesid in (SELECT itunesid FROM (SELECT DISTINCT name, itunesid FROM tracks) GROUP BY itunesid HAVING COUNT(name) > 1);`

Duplicate sort names
`SELECT DISTINCT itunesid, sortname FROM tracks WHERE itunesid in (SELECT itunesid FROM (SELECT DISTINCT sortname, itunesid FROM tracks) GROUP BY itunesid HAVING COUNT(sortname) > 1);`
Bogus trackNumbers:

`SELECT DISTINCT itunesid, name, artist, album, tracknumber FROM tracks WHERE itunesid IN (SELECT itunesid FROM (SELECT DISTINCT tracknumber, itunesid FROM TRACKS) GROUP BY itunesid HAVING COUNT(tracknumber) > 1);`
Bogus Disccount

SELECT DISTINCT itunesid, name, artist, album, disccount FROM tracks WHERE itunesid IN (SELECT itunesid FROM (SELECT DISTINCT disccount, itunesid FROM TRACKS) GROUP BY itunesid HAVING COUNT(disccount) > 1);
Bogus Discnumber

SELECT DISTINCT itunesid, name, artist, album, discnumber FROM tracks WHERE itunesid IN (SELECT itunesid FROM (SELECT DISTINCT discnumber, itunesid FROM TRACKS) GROUP BY itunesid HAVING COUNT(discnumber) > 1);

## Find Duplicate values for all column names via shell script
`% for C in `sqlite3 ~/Desktop/flat-dbs/11.fix.11.db "SELECT name FROM PRAGMA_TABLE_INFO('tracks') WHERE name NOT IN ('id', 'itunesid', 'tag') AND name NOT LIKE '%date%';"` ; do echo "column: $C" && sqlite3 ~/Desktop/flat-dbs/11.fix.11.db "SELECT DISTINCT itunesid, $C FROM tracks WHERE itunesid in (SELECT itunesid FROM (SELECT DISTINCT $C, itunesid FROM tracks) GROUP BY itunesid HAVING COUNT($C) > 1);" ;  done`