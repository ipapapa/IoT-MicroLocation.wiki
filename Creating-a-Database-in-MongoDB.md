MongoDB is a document database that provides high performance, high availability, and easy scalability. MongoDB stores data in JSON-like documents that can vary in structure. Related information is stored together for fast query access through the MongoDB query language.  our project, it was especially useful because one of the objectives in order to be able to improve the scalability of the project is to use a web service that would be backed up with a JSON database that can listen to the RESTFUL commands from the iOS and Raspberry Pi. The set up was with a Mac Operating System.

The following tools/code was used to get started/aid in debugging with a Java Driver
* <http://brew.sh>
* <http://mongodb.github.io/mongo-java-driver/2.13/getting-started/quick-tour/>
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
* 


### Download MongoDB Java Driver
### Write the Java application that will display/ retrieve a record, insert JSON database data

## Note
These were the initial steps that were taken prior to a recent adjustment that found that due to our preference, many elements of MySQL were preferred because it handles complex transactions (multi-row) , auditing. Code differences are included here <http://docs.mongodb.org/manual/reference/sql-comparison/>  We are also finding, however, that the possibility of using both MongoDB and MySQL a higher degree of functionality and personalization can be used as a result of the integration. 