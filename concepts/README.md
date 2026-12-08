<h1>
  <span class="headline">Fruits - Part 2</span>
  <span class="subhead">Why We Need a Database</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to explain persistent storage, documents, collections and Mongoose.

## Our problem: Data disappears when the server restarts

The array lives in the memory of our Node process. When the process stops, its contents are lost. Starting it again runs `const fruits = []` again.

Imagine a hospital losing every appointment each time its server restarts. Or a shop losing its orders. A real application needs **persistent storage**: data that survives a normal restart of the application.

A **database** is a system for storing and retrieving data. MongoDB is a document database. It stores records in documents that look similar to JavaScript objects. MongoDB normally persists them to disk.

For our app, the `fruits` database contains a `fruits` collection. That collection holds individual documents, such as an Apple document and a Mango document.

| Term | Think of it as |
| --- | --- |
| Database | A container for an application's data |
| Collection | A group of related documents, like a list of fruits |
| Document | A single record, similar to one object |
| `_id` | A unique identifier for a document |

MongoDB is the database system. **Mongoose** is a JavaScript package that helps our Node application describe and interact with MongoDB. **MongoDB Compass** is a visual tool that lets us inspect the stored documents. Compass is not the database itself.

The browser sends a request to Express. Our route uses Mongoose to read or change documents in MongoDB. After that operation finishes, Express sends a response to the browser.

We are not replacing Express or EJS. We are adding a way to save and retrieve data in the back end. The browser still speaks to Express.

🎓 **You Do:** In a clinic app, what could be the database, collection and document? Why is a database important for appointments?
