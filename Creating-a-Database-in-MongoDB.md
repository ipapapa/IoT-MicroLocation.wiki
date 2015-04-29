MongoDB is a document database that provides high performance, high availability, and easy scalability. MongoDB stores data in JSON-like documents that can vary in structure. Related information is stored together for fast query access through the MongoDB query language.  our project, it was especially useful because one of the objectives in order to be able to improve the scalability of the project is to use a web service that would be backed up with a JSON database that can listen to the RESTFUL commands from the iOS and Raspberry Pi. The set up was with a Mac Operating System.

The following tools/code was used to get started/aid in debugging with a Java Driver
* <http://brew.sh>
* <http://mongodb.github.io/mongo-java-driver/2.13/getting-started/quick-tour/>
* <http://www.tutorialspoint.com/mongodb/index.htm>
* <http://www.mkyong.com/tutorials/java-mongodb-tutorials/>
* <http://stackoverflow.com/questions/19346329/mongodb-refusing-connection-using-java-eclipse>

### Download MongoDB (with Homebrew) 
* Download or Update Homebrew (Paste this at a Terminal prompt.)
If you have not downloaded Homebrew:
    `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
If you have Homebrew on your Mac
    `brew update`
* Install the MongoDB Binaries
   `brew install mongodb`
* Create the data directory
    `mkdir -p /data/db`
* Run mongodb with `mongod`

### Create a database
* Start a database with a name using the `use DATABASE_NAME` syntax. In our case `use iot_db`
* You will be brought to a database. To confirm, `show dbs`. iot_db should print
* Now create a 'collection' using the syntax `db.createCollection(name, options)` (name is name of collection to be created. Options is a document and used to specify configuration of collection). In our case, `db.db.createCollection("ibeacons")`. To confirm, `show collections`. ibeacons should print.
* To insert data into MongoDB collection, you need to use MongoDB's insert() with syntax `db.COLLECTION_NAME.insert(document)`. 
The following code format can be used and changes with the amount of ibeacons used
`db.ibeacons.insert([
{title: iBeacon01  , guid:0000001, uuid:0000001, major:0000001, minor:0000001}
])`
* To save the data into MongoDB collection, use the save()method with syntax `db.post.save(document)`. We used `db.ibeacons.save`. To update the data in this collection, use `db.ibeacons.update`.

## Note
These were the initial steps that were taken prior to a recent adjustment that found that due to our preference, many elements of MySQL were preferred because it handles complex transactions (multi-row) and auditing. Code differences are included here <http://docs.mongodb.org/manual/reference/sql-comparison/>  We are also finding, however, that the possibility of using both MongoDB and MySQL a higher degree of functionality and personalization can be used as a result of the integration. 