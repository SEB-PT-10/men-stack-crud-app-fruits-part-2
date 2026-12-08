<h1>
  <span class="headline">Fruits - Part 2</span>
  <span class="subhead">Why We Need a Database</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to explain persistent storage, documents, collections and Mongoose.

## Data disappears when the server restarts

The array lives in the memory of our Node process. When the process stops, its contents are lost. Starting it again runs `const fruits = []` again.

Imagine a hospital losing every appointment each time its server restarts. Or a shop losing its orders. A real application needs **persistent storage**: data that survives a normal restart of the application.

A **database** is a system for storing and retrieving data. MongoDB is a document database. It stores records in documents that look similar to JavaScript objects. MongoDB normally persists them to disk.

## Why MongoDB?

MongoDB is used by over **67,000 customers**, including approximately **75% of Fortune 100 companies**.

### **Well-known companies using MongoDB**

| Company           | What they use MongoDB for                              |
| ----------------- | ------------------------------------------------------ |
| **Adobe**         | Managing large amounts of digital content              |
| **Toyota**        | Connected vehicles, safety systems and smart factories |
| **Delivery Hero** | Managing a catalog of over 100 million products        |
| **Vodafone**      | Internet of Things (IoT) applications and services     |
| **Wells Fargo**   | Card payment processing                                |
| **Forbes**        | Digital publishing and content management              |
| **Coinbase**      | Cryptocurrency platform data                           |
| **CARFAX**        | Billions of vehicle history records                    |
| **AstraZeneca**   | Genetic research and drug development                  |
| **Decathlon**     | Managing product prices globally                       |
| **Michelin**      | Monitoring applications                                |


### **Other notable customers**

- Anthropic (creators of Claude)
- ElevenLabs
- L'Oréal
- Volvo Connect
- Financial Times
- TUI
- Okta
- Palo Alto Networks

[Companies using MongoDB in 2026](https://technologychecker.io/technology/mongodb)

### **Why is this relevant to our Fruits application?**

Although we're learning MongoDB by storing simple fruit documents, the same fundamental database operations are used in real-world applications.

| Our Fruits application | Real-world application              |
| ---------------------- | ----------------------------------- |
| Create a fruit         | Register a customer                 |
| Find all fruits        | Display an online store's products  |
| Find a fruit by ID     | Retrieve a patient's medical record |
| Update a fruit         | Change a hotel reservation          |
| Delete a fruit         | Remove a shopping cart item         |

The scale and complexity change, but the fundamental **CRUD operations remain the same**.

You can explore more examples through [MongoDB's official customer case studies](https://www.mongodb.com/solutions/customer-case-studies?utm_source=chatgpt.com).

## Our Database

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
