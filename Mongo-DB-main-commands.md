1. Open up terminal and type mongod to start the MongoDB server
2. Open up another terminal and type mongo to connect to MongoDB database server
3. Find database you're in: db
4. List databases: show databases
5. Go to a database: use <name>
6. To create a new database : use <name> . If name is not taken, it creates a new database and takes you there
7. Create collection (equivalent of table in SQL): db.createCollection("myCollection")
8. Insert documents (equivalent of rows) into your collection:
	db.myCollection.insertOne(
		{ "name" : "anna",
		  "age" : 26
		}
	)
9. You can also use insertMany() to add several documents at once
10. Query all data from your collection: db.myCollection.find()
11. Make it all data query pretty: db.myCollection.find().pretty()
12. Delete document: db.myCollection.remove({name: "anna"});
13. Delete all documents within a collection (but keep the collection): db.myCollection.drop();
14. Delete all documents and their collection: db.myCollection.remove({});