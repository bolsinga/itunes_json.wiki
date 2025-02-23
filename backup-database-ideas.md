# Overview

* Make the flat db with the tag as an added column.
* Add ability to update an existing flat db.
* Need to be able to learn what tag to use
  * get it from a git repository, or
  * get it from the latest entry on the db, or
  * manually get it form the command line.
* Music.app has incorrect data, and thus history serves as truth.
  * Reoccurring repairs
    * [date added](https://github.com/bolsinga/itunes_json/pull/706) (floating TZ)
    * [date released](https://github.com/bolsinga/itunes_json/pull/708) (floating TZ)
    * [date played](https://github.com/bolsinga/itunes_json/pull/711) (floating TZ and lost items)
    * [play count](https://github.com/bolsinga/itunes_json/pull/711) (lost over time)
    * duration (seems to update at irregular times)
  * Will need to repair this data as it goes into the backup db
  * Backup db will need [tables of known repairs](https://github.com/bolsinga/itunes_json/issues/727).
    * When tracks are added to the backup table, they will have to be repaired by these tables.

# Backup

* Back up current tracks to an in-memory db
* Open existing backup db.
* Merge current tracks into backup db, after applying the backup repair tables.

# Future

* Run the git repository backup and the backup db process 5 minutes apart.
* Once the backup db process seems stable, the git repository may be retired.
* Use the backup DB to create the normalized DB.