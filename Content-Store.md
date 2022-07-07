**Content Store** is where we store the crawled contents. There are multiple ways for storage such as MySQL, MongoDB, and csv files.

Since we use MongoDB for now, here we only discuss the scenarios using MongoDB. Our database is called "ALTER_PRS" and the scraped items are in a collection called "LINKED_PRS". You can change these names in the corresponding files:

In `settings.py`,
```python
MONGO_HOST = 'localhost'
MONGO_PORT = '27017'
MONGO_DATABASE = 'ALTER_PRS'
```
In `pipelines.py`,
```python
collection_name = 'LINKED_PRS'
```

After having items in the database, we can start analyzing the data. Here are some useful scripts to reform the data:

### 1. Get all the issues have multiple pull requests
```
db.getCollection('LINKED_PRS').aggregate
([
    {
        $group: {
            _id : "$linked_issues",
            count: { $sum: 1 },
            linked_prs: { $push: "$_id"}
        }

    },
    {
        $match: {"count": { $gte: 2} }
    }
  ])
  .sort({
    _id: 1
  }
);
```

### 2. Delete all the pull requests whose link issue has less than two pull request
```
db.getCollection('LINKED_PRS').aggregate
([
    {
        $group: {
            _id : "$linked_issues",
            count: { $sum: 1 },
            linked_prs: { $push: "$_id"}
        }

    },
    {
        $match: {"count": { $lt: 2} }  // less than 2
    }
  ])
  .forEach(function(doc) {
    db.getCollection("LINKED_PRS").remove({ "_id": doc.linked_prs[0] });
});
```

### 3. Show the number of pull requests for each project
```
db.LINKED_PRS.aggregate([{$group : {_id : "$project_name", pr_num : {$sum : 1}}}])
```

### 4. Get all the pull requests of a specified project

```
// You need to change the value of "project_name"
db.LINKED_PRS.find({"project_name": "xxx/xxxproject"});
```