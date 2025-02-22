### iTunes Database Updates

main is the database being added to
newer is the newest database.

ATTACH DATABASE "iTunes-2006-02-01/iTunes-2006-02-01.db" AS newer;

New Artists:
SELECT * FROM newer.artists n LEFT JOIN main.artists m ON m.name = n.name WHERE m.id IS NULL;

New Albums:
SELECT * FROM newer.albums n LEFT JOIN main.albums m ON m.name = n.name WHERE m.id IS NULL;

Difference in song counts (may be used to learn if the 2 dbs are different):
SELECT (SELECT COUNT(id) FROM newer.songs) - (SELECT COUNT(id) FROM main.songs);

Current last played date:
SELECT date FROM main.plays ORDER BY date DESC LIMIT 1;

Plays in newer occurring after last date played in main:
SELECT * FROM newer.plays WHERE date > (SELECT date FROM main.plays ORDER BY date DESC LIMIT 1);

Add new artists to main ("drops" what the IDs are...)
INSERT INTO artists (name, sortname) SELECT n.name, n.sortname FROM newer.artists n LEFT JOIN main.artists m ON m.name = n.name WHERE m.id IS NULL;

Possible way to add new items and get the ids via sqlite library. Basically add one item at a time, get the last row id, see if last row id has changed. If it has changed, try again. if not end.
sqlite> SELECT COUNT(id) FROM main.artists;
449
sqlite> SELECT COUNT(id) FROM newer.artists;
451
sqlite> INSERT INTO main.artists (name, sortname) SELECT n.name, n.sortname FROM newer.artists n LEFT JOIN main.artists m ON m.name = n.name WHERE m.id IS NULL LIMIT 1;
sqlite> SELECT last_insert_rowid();
450
sqlite> INSERT INTO main.artists (name, sortname) SELECT n.name, n.sortname FROM newer.artists n LEFT JOIN main.artists m ON m.name = n.name WHERE m.id IS NULL LIMIT 1;
sqlite> SELECT last_insert_rowid();
451
sqlite> SELECT COUNT(id) FROM main.artists;
451
sqlite> INSERT INTO main.artists (name, sortname) SELECT n.name, n.sortname FROM newer.artists n LEFT JOIN main.artists m ON m.name = n.name WHERE m.id IS NULL LIMIT 1;
sqlite> SELECT last_insert_rowid();
451

Once New Artist IDs are known. This means <newer_artist_id> -> last_insert_rowid() as a mapping.
sqlite> INSERT INTO main.artists (name, sortname) SELECT n.name, n.sortname FROM newer.artists n WHERE id=<newer_artist_id>;
sqlite> SELECT last_insert_rowid();
450

This is getting there. 3 songs below appear twice because they are songs by the same artist that show up on different albums.

sqlite> CREATE VIEW last_played_date AS SELECT date FROM main.plays ORDER BY date DESC LIMIT 1;
sqlite> SELECT * FROM newer.plays AS np WHERE date > (SELECT * FROM last_played_date);
find ~/Documents/code/dbs/ -type f -name "*.db" | sortsqlite> .database
main: /Users/bolsinga/Documents/code/TESTING-DBS/main/iTunes-2024-01-24.db r/w
newer: /Users/bolsinga/Documents/code/TESTING-DBS/newer/iTunes-2024-01-25.db r/w

playdates are not unique! there are many “plays” that have the same playdate somehow. this seems to make joins of plays harder. See below:
neu:git bolsinga$ sqlite3 ../../dbs/iTunes-2007-08-01/*db
sqlite> SELECT COUNT(*) FROM plays;
8210
sqlite> SELECT COUNT(DISTINCT date) FROM plays;
7589
sqlite> SELECT COUNT(DISTINCT id) FROM plays;
8210

I’m liking where this is taking me. This tracks view should be in each db by default. Done with [#233](https://github.com/bolsinga/itunes_json/pull/233)

CREATE VIEW newer.tracks AS SELECT s.name AS sname, s.trackNumber AS track, a.name AS aname, al.name AS alname, p.date AS date, p.delta as delta FROM newer.songs s LEFT JOIN newer.artists a ON s.artistid=a.id LEFT JOIN newer.albums al ON s.albumid=al.id LEFT JOIN newer.plays p ON s.id=p.songid

This finds new plays, but seems to still have an issue with The Shins “Mine's Not a High Horse”.

SELECT n.sname AS song, n.aname AS artist, n.alname AS album, (CASE WHEN o.date IS NULL THEN "n/a" ELSE (CASE WHEN n.date > o.date THEN "OK" ELSE "badDate" END) END) AS dateCheck, (CASE WHEN o.delta IS NULL THEN 0 ELSE o.delta END) AS odelta, n.date AS ndate, n.delta AS ndelta, (CASE WHEN o.delta IS NULL THEN "n/a" ELSE (CASE WHEN n.delta > o.delta THEN "OK" ELSE "badCount" END) END) AS countCheck FROM newer.tracks n LEFT JOIN main.tracks o ON (n.sname=o.sname AND n.track=o.track AND n.aname=o.aname AND n.alname=o.alname) WHERE (n.date IS NOT NULL AND (o.date IS NULL OR n.date!=o.date)) ORDER BY ndate;

I see songs duplicated, just different ituneid and durations. Maybe add a new “human constraint”?
UNIQUE(name, artistid, albumid, tracknumber, year),

neu:git bolsinga$ sqlite3 ../../dbs/iTunes-2015-10-01/*.db
sqlite> SELECT * FROM tracks WHERE song LIKE "%Happy Death Men%";
350|All That Jazz/Happy Death Men (Non-Album Track)|2|223|The Flaming Lips|968|Wastin' Pigs is Still Radical - EP|2264|2009-08-25T15:55:42Z|13
351|All That Jazz/Happy Death Men (Non-Album Track)|2|223|The Flaming Lips|968|Wastin' Pigs is Still Radical - EP|2265|2009-08-25T15:55:42Z|13
sqlite> SELECT * FROM songs WHERE id=350;
350|All That Jazz/Happy Death Men (Non-Album Track)||10575350217015103435|223|968||2|1991|334133|2004-01-05T20:49:05Z|2003-12-16T08:00:00Z|
sqlite> SELECT * FROM songs WHERE id=351;
351|All That Jazz/Happy Death Men (Non-Album Track)||14080182497933194455|223|968||2|1991|334093|2004-01-05T21:49:05Z|1991-10-31T00:00:00Z|

### Database “Rules” When Updating

- playCount only increases
    - if it goes to “0”, do not change.
    - if it is > 0 but less than play count, need to increment. 
    - How to know when to stop? perhaps a date?
- playDateUTC only increases
    - just accept what it is, so long as it is not backwards in time.
    - This may allow date to not be modified.
- dateAdded does not change
    - just keeping the original add date may allow dates to not be modified.
- dateRelease does not change
    - just keep the original; this may allow dates to not be modified.
- Composer can change; take the latest, unless it is empty.
- Sortname can change; take the latest, unless it is empty.
- duration can change; take the latest unless it is empty
- year can change; take the latest unless empty


Had the idea to start with “today’s” database, and record the play counts only from the old database to the newest.
* It has all the songs already.
* Just take its dates as truth. playdates from old database can be assumed correct?
* possible a song was played that was removed in the future.
* Still have to find new artists, albums, songs, plays for “tomorrow” snapshot.
    * advantage is that it will happen “now” (in realtime) and it will be more clear with context what is happening.
    * trying to figure that out for snapshots from 10 years ago may be less clear.
* Artist names (like Bonnie ‘Prince’ Billy) change over time.

It’s best to build it going forward, as that is what will be necessary day to day.
* A different kind of repair can occur to update artist name, sort names, etc.
* this can be in the sqlite native code perhaps, driven by a data file of repairs to make.

- Start with updating artists along the way. Once arrive at “today” compare the artist count. and diff the tables.
- Then proceed to Albums
- Songs will be harder, as they have foreign keys to artists and albums.

Look at current plays. 
* Look for song in newer plays.
* Verify delta >= current
* Verify date >= current

### Song History Schema


To get total playcounts for a song, go through play_history and sum the song_id counts. This is because a song may have been played > 1 time between recording data

to get very last playdate, order history by date and take the last one

archives up to iTunes-2020-11-01.json.gz encode all keys as strings, not values.

look into “disabled” key values in the json. what does this mean? It means “userDisabled” from MediaItem. I expect none to be disabled, for example . Verified that none are currently disabled.

also “unplayed”? Seems to all be videos. Ignore

store “comments”, “releaseDate”

store “composer”, “dateModified” (sometimes dateModified precedes dateAdded???)

Handle zero playcounts but have a last played date state that is in Music.app right now. :(
—> Find these with: SELECT s.name, a.name, p.date, p.delta FROM songs s, artists a, plays p WHERE s.artistid=a.id AND p.songid=s.id AND p.delta=0;
—> This seems to have happened with Apple Music Match on 10/23 10/24 2023. The old play counts are recorded in older JSON. Repair can fix the broken ones. Then the data in Music.app can also be hand modified via the UI to fix them again going forward. Seems to be songs downloaded from the iTunes store only.

add more SQL CHECKS (name length > 0) etc

iTunes persistentID seems to be able to change. -> MAYBE NOT?

Play Dates can change by One Hour
Play date can change. See Chet Atkins Yesterday- last played in 2004 consistently.  Or sure why this changes yet. It changes when using iTunes Library directly too. Perhaps that can be used as a signal as to if all the other dates are off? Look into where the offset started. Was it once the library was used? Also look into if the conversion is being done properly. I suspect it is not. Double checked with time-test. Seems OK.

Yesterday|Chet Atkins|2004-02-04T23:32:22Z -> This seems to be the “true” time. 

OK. The times change around DST changes —> EXCEPT on 12/02/2023 where is is not a DST time change. Need to figure out if that is a bug or just that now it is doing the correct thing, and it had not previously. 

See https://github.com/bolsinga/itunes_json/pull/197 -> this will try to see if this happens again in the future.

Yesterday|Chet Atkins|2004-02-04T23:32:22Z

Original date in oldest XML file:
                        <key>Play Date UTC</key><date>2004-02-05T00:32:22Z</date>

Today, using iTunesLibrary (and MusicKit): 2004-02-04T23:32:22Z

diff -uw itunes_backups_xml/iTunes-2006-01-01.xml itunes_backups_xml/iTunes-2006-05-01.xml

diff -uw <(gzip -cd ../itunes_backups/iTunes-2006-01-01.json.gz) <(gzip -cd ../itunes_backups/iTunes-2006-05-01.json.gz)

In fact all dates can change. Here is how I determined this. First count how many “playDateUTC” are removed when we know the date for “yesterday” has changed:

diff -uw <(gzip -cd ../itunes_backups/iTunes-2006-01-01.json.gz) <(gzip -cd ../itunes_backups/iTunes-2006-05-01.json.gz) | grep "\- *\"playDateUTC\"" | wc -l
    7127

Then Count how many “playDateUTC” were there in the first place:

gzip -cd ../itunes_backups/iTunes-2006-01-01.json.gz | grep "\"playDateUTC\"" | wc -l
    7127

Since the number is the same, it shows that every playDateUTC changed. Need to look for those removed, in case there are more songs added (as is the case for these two snapshots).

**Played Songs In Order**
SELECT s.name, a.name, p.date, p.delta FROM songs s, artists a, plays p WHERE s.artistid=a.id AND p.songid=s.id ORDER by p.date;

**Possibly Eliminate Nested SELECT statements:**
SELECT last_insert_rowid(); <-> sqlite3_last_insert_rowid()

### More Ideas

- [ ] Artists played on this day
- [ ] Albums played on this day
- [ ] Artist play time line scrubber (swipe to next/previous day)
- [ ] Album Art play time scroller 
- [ ] Listened to the first time today

**Superchunk Everything Hurts / Making a Break**
* -> starts as a single, becomes Disc 2 of Wild Loneliness, while the single is still around. ugh.
* Need to add a Change Disc Count / Number feature.
* Decide the way forward
* iTunes-2023-02-14 is when the doubling occurred somehow or other.

**The Flaming Lips - All That Jazz/Happy Death Men (Non-Album Track)**
* This gets another version along side it iTunes-2015-10-01. it will also “go away” and come back as a double.
* Perhaps need to ignore and combine plays.

**Wilco iTunes-2023-12-02**
* Suddenly the most recent play date is lost; so weird. I think the final sql code should just not let things go backwards.
iTunes-2023-11-30 71   Please Be Patient With Me  7      1    Wilco   4     Sky Blue Sky  7    2011-11-02T04:04:25Z  11   
iTunes-2023-12-01 71   Please Be Patient With Me  7      1    Wilco   4     Sky Blue Sky  81   2023-11-30T20:50:33Z  12   
iTunes-2023-12-02 71   Please Be Patient With Me  7      1    Wilco   4     Sky Blue Sky  3    2011-11-02T03:04:25Z  11iTunes Database Updates

main is the database being added to
newer is the newest database.

ATTACH DATABASE "iTunes-2006-02-01/iTunes-2006-02-01.db" AS newer;

New Artists:
SELECT * FROM newer.artists n LEFT JOIN main.artists m ON m.name = n.name WHERE m.id IS NULL;

New Albums:
SELECT * FROM newer.albums n LEFT JOIN main.albums m ON m.name = n.name WHERE m.id IS NULL;

Difference in song counts (may be used to learn if the 2 dbs are different):
SELECT (SELECT COUNT(id) FROM newer.songs) - (SELECT COUNT(id) FROM main.songs);

Current last played date:
SELECT date FROM main.plays ORDER BY date DESC LIMIT 1;

Plays in newer occurring after last date played in main:
SELECT * FROM newer.plays WHERE date > (SELECT date FROM main.plays ORDER BY date DESC LIMIT 1);

Add new artists to main ("drops" what the IDs are...)
INSERT INTO artists (name, sortname) SELECT n.name, n.sortname FROM newer.artists n LEFT JOIN main.artists m ON m.name = n.name WHERE m.id IS NULL;

Possible way to add new items and get the ids via sqlite library. Basically add one item at a time, get the last row id, see if last row id has changed. If it has changed, try again. if not end.
sqlite> SELECT COUNT(id) FROM main.artists;
449
sqlite> SELECT COUNT(id) FROM newer.artists;
451
sqlite> INSERT INTO main.artists (name, sortname) SELECT n.name, n.sortname FROM newer.artists n LEFT JOIN main.artists m ON m.name = n.name WHERE m.id IS NULL LIMIT 1;
sqlite> SELECT last_insert_rowid();
450
sqlite> INSERT INTO main.artists (name, sortname) SELECT n.name, n.sortname FROM newer.artists n LEFT JOIN main.artists m ON m.name = n.name WHERE m.id IS NULL LIMIT 1;
sqlite> SELECT last_insert_rowid();
451
sqlite> SELECT COUNT(id) FROM main.artists;
451
sqlite> INSERT INTO main.artists (name, sortname) SELECT n.name, n.sortname FROM newer.artists n LEFT JOIN main.artists m ON m.name = n.name WHERE m.id IS NULL LIMIT 1;
sqlite> SELECT last_insert_rowid();
451

Once New Artist IDs are known. This means <newer_artist_id> -> last_insert_rowid() as a mapping.
sqlite> INSERT INTO main.artists (name, sortname) SELECT n.name, n.sortname FROM newer.artists n WHERE id=<newer_artist_id>;
sqlite> SELECT last_insert_rowid();
450

This is getting there. 3 songs below appear twice because they are songs by the same artist that show up on different albums.

sqlite> CREATE VIEW last_played_date AS SELECT date FROM main.plays ORDER BY date DESC LIMIT 1;
sqlite> SELECT * FROM newer.plays AS np WHERE date > (SELECT * FROM last_played_date);
find ~/Documents/code/dbs/ -type f -name "*.db" | sortsqlite> .database
main: /Users/bolsinga/Documents/code/TESTING-DBS/main/iTunes-2024-01-24.db r/w
newer: /Users/bolsinga/Documents/code/TESTING-DBS/newer/iTunes-2024-01-25.db r/w

playdates are not unique! there are many “plays” that have the same playdate somehow. this seems to make joins of plays harder. See below:
neu:git bolsinga$ sqlite3 ../../dbs/iTunes-2007-08-01/*db
sqlite> SELECT COUNT(*) FROM plays;
8210
sqlite> SELECT COUNT(DISTINCT date) FROM plays;
7589
sqlite> SELECT COUNT(DISTINCT id) FROM plays;
8210

I’m liking where this is taking me. This tracks view should be in each db by default. Done with [#233](https://github.com/bolsinga/itunes_json/pull/233)

CREATE VIEW newer.tracks AS SELECT s.name AS sname, s.trackNumber AS track, a.name AS aname, al.name AS alname, p.date AS date, p.delta as delta FROM newer.songs s LEFT JOIN newer.artists a ON s.artistid=a.id LEFT JOIN newer.albums al ON s.albumid=al.id LEFT JOIN newer.plays p ON s.id=p.songid

This finds new plays, but seems to still have an issue with The Shins “Mine's Not a High Horse”.

SELECT n.sname AS song, n.aname AS artist, n.alname AS album, (CASE WHEN o.date IS NULL THEN "n/a" ELSE (CASE WHEN n.date > o.date THEN "OK" ELSE "badDate" END) END) AS dateCheck, (CASE WHEN o.delta IS NULL THEN 0 ELSE o.delta END) AS odelta, n.date AS ndate, n.delta AS ndelta, (CASE WHEN o.delta IS NULL THEN "n/a" ELSE (CASE WHEN n.delta > o.delta THEN "OK" ELSE "badCount" END) END) AS countCheck FROM newer.tracks n LEFT JOIN main.tracks o ON (n.sname=o.sname AND n.track=o.track AND n.aname=o.aname AND n.alname=o.alname) WHERE (n.date IS NOT NULL AND (o.date IS NULL OR n.date!=o.date)) ORDER BY ndate;

I see songs duplicated, just different ituneid and durations. Maybe add a new “human constraint”?
UNIQUE(name, artistid, albumid, tracknumber, year),

neu:git bolsinga$ sqlite3 ../../dbs/iTunes-2015-10-01/*.db
sqlite> SELECT * FROM tracks WHERE song LIKE "%Happy Death Men%";
350|All That Jazz/Happy Death Men (Non-Album Track)|2|223|The Flaming Lips|968|Wastin' Pigs is Still Radical - EP|2264|2009-08-25T15:55:42Z|13
351|All That Jazz/Happy Death Men (Non-Album Track)|2|223|The Flaming Lips|968|Wastin' Pigs is Still Radical - EP|2265|2009-08-25T15:55:42Z|13
sqlite> SELECT * FROM songs WHERE id=350;
350|All That Jazz/Happy Death Men (Non-Album Track)||10575350217015103435|223|968||2|1991|334133|2004-01-05T20:49:05Z|2003-12-16T08:00:00Z|
sqlite> SELECT * FROM songs WHERE id=351;
351|All That Jazz/Happy Death Men (Non-Album Track)||14080182497933194455|223|968||2|1991|334093|2004-01-05T21:49:05Z|1991-10-31T00:00:00Z|

Database “Rules” When Updating

- playCount only increases
    - if it goes to “0”, do not change.
    - if it is > 0 but less than play count, need to increment. 
    - How to know when to stop? perhaps a date?
- playDateUTC only increases
    - just accept what it is, so long as it is not backwards in time.
    - This may allow date to not be modified.
- dateAdded does not change
    - just keeping the original add date may allow dates to not be modified.
- dateRelease does not change
    - just keep the original; this may allow dates to not be modified.
- Composer can change; take the latest, unless it is empty.
- Sortname can change; take the latest, unless it is empty.
- duration can change; take the latest unless it is empty
- year can change; take the latest unless empty


Had the idea to start with “today’s” database, and record the play counts only from the old database to the newest.
* It has all the songs already.
* Just take its dates as truth. playdates from old database can be assumed correct?
* possible a song was played that was removed in the future.
* Still have to find new artists, albums, songs, plays for “tomorrow” snapshot.
    * advantage is that it will happen “now” (in realtime) and it will be more clear with context what is happening.
    * trying to figure that out for snapshots from 10 years ago may be less clear.
* Artist names (like Bonnie ‘Prince’ Billy) change over time.

It’s best to build it going forward, as that is what will be necessary day to day.
* A different kind of repair can occur to update artist name, sort names, etc.
* this can be in the sqlite native code perhaps, driven by a data file of repairs to make.

- Start with updating artists along the way. Once arrive at “today” compare the artist count. and diff the tables.
- Then proceed to Albums
- Songs will be harder, as they have foreign keys to artists and albums.

Look at current plays. 
* Look for song in newer plays.
* Verify delta >= current
* Verify date >= current

Song History Schema


To get total playcounts for a song, go through play_history and sum the song_id counts. This is because a song may have been played > 1 time between recording data

to get very last playdate, order history by date and take the last one

archives up to iTunes-2020-11-01.json.gz encode all keys as strings, not values.

look into “disabled” key values in the json. what does this mean? It means “userDisabled” from MediaItem. I expect none to be disabled, for example . Verified that none are currently disabled.

also “unplayed”? Seems to all be videos. Ignore

store “comments”, “releaseDate”

store “composer”, “dateModified” (sometimes dateModified precedes dateAdded???)

Handle zero playcounts but have a last played date state that is in Music.app right now. :(
—> Find these with: SELECT s.name, a.name, p.date, p.delta FROM songs s, artists a, plays p WHERE s.artistid=a.id AND p.songid=s.id AND p.delta=0;
—> This seems to have happened with Apple Music Match on 10/23 10/24 2023. The old play counts are recorded in older JSON. Repair can fix the broken ones. Then the data in Music.app can also be hand modified via the UI to fix them again going forward. Seems to be songs downloaded from the iTunes store only.

add more SQL CHECKS (name length > 0) etc

iTunes persistentID seems to be able to change. -> MAYBE NOT?

Play Dates can change by One Hour
Play date can change. See Chet Atkins Yesterday- last played in 2004 consistently.  Or sure why this changes yet. It changes when using iTunes Library directly too. Perhaps that can be used as a signal as to if all the other dates are off? Look into where the offset started. Was it once the library was used? Also look into if the conversion is being done properly. I suspect it is not. Double checked with time-test. Seems OK.

Yesterday|Chet Atkins|2004-02-04T23:32:22Z -> This seems to be the “true” time. 

OK. The times change around DST changes —> EXCEPT on 12/02/2023 where is is not a DST time change. Need to figure out if that is a bug or just that now it is doing the correct thing, and it had not previously. 

See https://github.com/bolsinga/itunes_json/pull/197 -> this will try to see if this happens again in the future.

Yesterday|Chet Atkins|2004-02-04T23:32:22Z

Original date in oldest XML file:
                        <key>Play Date UTC</key><date>2004-02-05T00:32:22Z</date>

Today, using iTunesLibrary (and MusicKit): 2004-02-04T23:32:22Z

diff -uw itunes_backups_xml/iTunes-2006-01-01.xml itunes_backups_xml/iTunes-2006-05-01.xml

diff -uw <(gzip -cd ../itunes_backups/iTunes-2006-01-01.json.gz) <(gzip -cd ../itunes_backups/iTunes-2006-05-01.json.gz)

In fact all dates can change. Here is how I determined this. First count how many “playDateUTC” are removed when we know the date for “yesterday” has changed:

diff -uw <(gzip -cd ../itunes_backups/iTunes-2006-01-01.json.gz) <(gzip -cd ../itunes_backups/iTunes-2006-05-01.json.gz) | grep "\- *\"playDateUTC\"" | wc -l
    7127

Then Count how many “playDateUTC” were there in the first place:

gzip -cd ../itunes_backups/iTunes-2006-01-01.json.gz | grep "\"playDateUTC\"" | wc -l
    7127

Since the number is the same, it shows that every playDateUTC changed. Need to look for those removed, in case there are more songs added (as is the case for these two snapshots).

Played Songs In Order
SELECT s.name, a.name, p.date, p.delta FROM songs s, artists a, plays p WHERE s.artistid=a.id AND p.songid=s.id ORDER by p.date;

Possibly Eliminate Nested SELECT statements:
SELECT last_insert_rowid(); <-> sqlite3_last_insert_rowid()

More Ideas

- [ ] Artists played on this day
- [ ] Albums played on this day
- [ ] Artist play time line scrubber (swipe to next/previous day)
- [ ] Album Art play time scroller 
- [ ] Listened to the first time today

Superchunk Everything Hurts / Making a Break
* -> starts as a single, becomes Disc 2 of Wild Loneliness, while the single is still around. ugh.
* Need to add a Change Disc Count / Number feature.
* Decide the way forward
* iTunes-2023-02-14 is when the doubling occurred somehow or other.

The Flaming Lips - All That Jazz/Happy Death Men (Non-Album Track)
* This gets another version along side it iTunes-2015-10-01. it will also “go away” and come back as a double.
* Perhaps need to ignore and combine plays.

Wilco iTunes-2023-12-02
* Suddenly the most recent play date is lost; so weird. I think the final sql code should just not let things go backwards.
iTunes-2023-11-30 71   Please Be Patient With Me  7      1    Wilco   4     Sky Blue Sky  7    2011-11-02T04:04:25Z  11   
iTunes-2023-12-01 71   Please Be Patient With Me  7      1    Wilco   4     Sky Blue Sky  81   2023-11-30T20:50:33Z  12   
iTunes-2023-12-02 71   Please Be Patient With Me  7      1    Wilco   4     Sky Blue Sky  3    2011-11-02T03:04:25Z  11