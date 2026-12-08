<h1>
  <span class="headline">Fruits - Part 2</span>
  <span class="subhead">Connect to MongoDB Atlas</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to connect the existing Express app to a MongoDB Atlas database.

## Our app needs a way to reach the database

Our Express app runs on our computer. Our MongoDB database runs in the cloud, hosted by **MongoDB Atlas**.

We will use **Mongoose**, a JavaScript package, to connect our app to MongoDB and work with its data.

Before continuing, complete the MongoDB Atlas setup lab. You should have a cluster, a database user, and your current IP address added to the project's IP access list.

## 1. Install the packages

Stop nodemon with **Ctrl+C**, then run:

```bash
npm i mongoose dotenv
touch .env
```

- **mongoose** helps our app work with MongoDB.
- **dotenv** loads settings from our `.env` file.

Confirm that `.gitignore` includes:

```text
node_modules
.env
```

Our connection string contains a password, so we keep it in `.env` and exclude that file from Git tracking.

## 2. Get your Atlas connection string

In MongoDB Atlas:

1. Find your cluster and click **Connect**.
2. Select **Drivers**.
3. Choose **Node.js**.
4. Copy the connection string.

In `.env`, add `MONGODB_URI=` followed by your connection string.

Update the username and password placeholders using your **database user's credentials**. These are separate from your Atlas website login.

**Remove any angle brackets `< >` in your connection string**

Add `fruits` after `.net/` and before the `?`. Keep the options after the `?` unchanged.

Your completed line will look similar to this:

```text
MONGODB_URI="mongodb+srv://YOUR_USERNAME:YOUR_PASSWORD@YOUR_CLUSTER.mongodb.net/fruits?retryWrites=true&w=majority"
```

Use your own credentials and the exact cluster address copied from Atlas.

The connection string tells Mongoose **where to connect**, **which credentials to use**, and **which database to use**. Here, our database is named `fruits`.

> 💡 Special characters in usernames or passwords need URL encoding. For example, `@` becomes `%40`.

## 3. Load the connection string

At the very top of `server.js`, add:

```js
const dotenv = require('dotenv')
dotenv.config()

const mongoose = require('mongoose')
```

`dotenv.config()` loads the settings from `.env`. We can then access our connection string using:

```js
process.env.MONGODB_URI
```

## 4. Connect to MongoDB

After `const app = express()`, add:

```js
mongoose.connect(process.env.MONGODB_URI).catch((error) => {
  console.log('MongoDB connection error:', error.message)
})

mongoose.connection.on('connected', () => {
  console.log(`Connected to MongoDB ${mongoose.connection.name} 🥭`)
})
```

- `mongoose.connect()` starts the connection using our connection string.
- `.catch()` runs its callback if the initial connection fails.
- The `'connected'` callback runs when Mongoose connects successfully.

> 💡 This is a reusable connection pattern. For now, focus on what each part does. We will explore asynchronous code in more detail later.

## 5. Check the connection

Start the app again:

```bash
nodemon server.js
```

Wait until the terminal displays:

```text
Connected to MongoDB fruits 🥭
```

If it does not connect, check your internet connection, database credentials, and Atlas IP access list. Restart nodemon after changing `.env`.

To inspect the database, use Atlas's data browser or connect Compass using your Atlas connection string.

> 💡 The `fruits` database may not appear until we first save data. Connecting does not automatically move our array into MongoDB. Our routes still use the array for now!

## 🎓 You Do: Choose a Database

Imagine we are building an appointments app using the same Atlas cluster.

Identify the part of our connection string that would change to select a database named `appointments`. Keep our actual `.env` file unchanged.

<details>
<summary><strong>💡 View solution</strong></summary>

<p>Change the database name from <code>fruits</code> to <code>appointments</code>.</p>

<p>The part containing <code>.net/fruits?</code> would become <code>.net/appointments?</code>. The cluster address and connection options would stay the same.</p>

</details>