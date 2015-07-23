## mongodb 사용 방법
* [npm:mongodb](https://www.npmjs.com/package/mongodb)

## mongodb 접속 샘플
```javascript
var MongoClient = require('mongodb').MongoClient,
    assert = require('assert');
 
// Connection URL 
var url = 'mongodb://infinite:infinite23874@ds053638.mongolab.com:53638/creativebulb';

// Use connect method to connect to the Server 
MongoClient.connect(url, function(err, db) {
  assert.equal(null, err);
  console.log("Connected correctly to server");
 
  findDocuments(db, function(docs) {
    console.log(docs);
    db.close();
  });
});

var findDocuments = function(db, callback) {
  // Get the documents collection 
  var collection = db.collection('members');
  // Find some documents 
  collection.find().toArray(function(err, docs) {
    assert.equal(err, null);
    callback(docs);
  });
};
```