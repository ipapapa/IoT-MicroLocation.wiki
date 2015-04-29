MongoDB is a document database that provides high performance, high availability, and easy scalability. MongoDB stores data in JSON-like documents that can vary in structure. Related information is stored together for fast query access through the MongoDB query language.  our project, it was especially useful because one of the objectives in order to be able to improve the scalability of the project is to use a web service that would be backed up with a JSON database that can listen to the RESTFUL commands from the iOS and Raspberry Pi. 

The following tools/code was used to get started/aid in debugging with a Java Driver
<http://mongodb.github.io/mongo-java-driver/2.13/getting-started/quick-tour/>
<http://www.mkyong.com/tutorials/java-mongodb-tutorials/>
<http://stackoverflow.com/questions/19346329/mongodb-refusing-connection-using-java-eclipse>

Setting it up
* Download MongoDB, MongoDB Java Driver, and Eclipse
* Set up and test run Mongo DB
* Write the Java application that will display/ retrieve a record, insert JSON database data

These were the initial steps that were taken prior to a recent adjustment that found that due to our preference, many elements of MySQL were preferred because it handles complex transactions (multi-row) , auditing. Code differences are included here <http://docs.mongodb.org/manual/reference/sql-comparison/>  We are also finding, however, that the possibility of using both MongoDB and MySQL a higher degree of functionality and personalization can be used as a result of the integration. 