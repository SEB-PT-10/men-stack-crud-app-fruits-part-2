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

## Why not a SQL Database?

You would typically choose a **NoSQL database like MongoDB** over a SQL database like PostgreSQL when your data is flexible, varied, or naturally represented as objects rather than rows and tables.

## **1. Flexible data structures**

Imagine we're building an online store that sells different types of products.

In a SQL database, we might have a products table:

| ID | Name    | Price | Size | Color | Storage |
| -- | ------- | ----- | ---- | ----- | ------- |
| 1  | T-shirt | $20   | M    | Blue  | NULL    |
| 2  | iPhone  | $800  | NULL | Black | 128GB   |
| 3  | Banana  | $1    | NULL | NULL  | NULL    |

Not every property is relevant to every product. We could redesign our tables to accommodate this, but that introduces additional complexity.

In MongoDB, documents in the same collection can have different properties:

```
{
  name: "T-shirt",
  price: 20,
  size: "M",
  color: "Blue"
}
```

```
{
  name: "iPhone",
  price: 800,
  color: "Black",
  storage: "128GB"
}
```

```
{
  name: "Banana",
  price: 1
}
```

This is particularly useful for product catalogs, content management systems and applications with evolving requirements.

## **2. Data can be stored together naturally**

Imagine we're building a blogging application.

![image](./assets/mongodb.png)

MongoDB allows us to store nested objects and arrays directly inside documents.

This can make retrieving related information simpler, particularly when we frequently need that information together.

## **3. Familiarity for JavaScript developers**

Consider a JavaScript object:

```
const fruit = {
  name: "Mango",
  color: "Yellow",
  isReadyToEat: true
}
```

A MongoDB document looks remarkably similar:

```
{
  _id: ObjectId("..."),
  name: "Mango",
  color: "Yellow",
  isReadyToEat: true
}
```

There's less translation between how we represent data in our application and how we store it in our database. This is one reason MongoDB pairs nicely with Node.js and Express.

## **4. Horizontal scaling**

MongoDB has built-in support for **sharding**, which allows data to be distributed across multiple servers.

Instead of storing everything on one machine, we distribute the data across multiple machines.

This can be useful for applications with enormous amounts of data. SQL databases can also scale horizontally, so this is not an exclusively NoSQL capability.

## **When would you choose one over the other?**

| Application                    | Possible choice | Why?                                          |
| ------------------------------ | --------------- | --------------------------------------------- |
| Social media platform          | NoSQL           | Varied content and nested data                |
| Product catalog                | NoSQL           | Different product attributes                  |
| Content management system      | NoSQL           | Flexible content structures                   |
| Banking system                 | SQL             | Strict data integrity                         |
| University registration system | SQL             | Many interconnected relationships             |
| Accounting system              | SQL             | Structured data and consistency               |
| Payroll system                 | SQL             | Predictable data structures and relationships |

These are preferences rather than absolute rules. MongoDB also supports schemas, relationships, validation and transactions, while modern SQL databases can support flexible JSON data.

**The main takeaway:** Neither database is inherently better than the other. The choice depends on the nature of your data, how your application accesses it, and what guarantees your application needs.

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
