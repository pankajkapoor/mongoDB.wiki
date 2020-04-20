**If one of the operation is not succeded then transaction will rollback to the initial state.**

**Mongodb is ATOMIC at document level. But with transaction, we get atomicity at all operations.**

> Steps for creating a Transaction:
```js
const session = db.getMongo().startSession();
session.startTransaction();
const usersColl = session.getDatabase("blog").users
const postsColl = session.getDatabase("blog").posts
usersColl.deleteOne({_id: ObjectId("5anjo89fnmi4krms0a")});
postsColl.deleteMany({_id: ObjectId("5anjo89fnmi4krms0a")});
..
..
..
..

session.commitTransaction(); // or session.abortTransaction();
```
