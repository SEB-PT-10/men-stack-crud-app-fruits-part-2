<h1>
  <span class="headline">Fruits - Part 2</span>
  <span class="subhead">Connect to MongoDB</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to connect the existing Express app to a MongoDB database.

## Problem: Our app needs a way to reach the database

For this lesson we use MongoDB Community Server running on our own computer. If it is not installed, follow [Local MongoDB setup](../use-mongodb-locally/README.md) first. If your instructor uses Atlas, you can use its connection string instead; the routes and model will be the same.

Stop nodemon with Ctrl+C and run:

```bash
npm i mongoose dotenv
touch .env
```

Add this to `.env`:

```text
MONGODB_URI=mongodb://127.0.0.1:27017/fruits
```

The connection string tells Mongoose where MongoDB is and which database to use. `127.0.0.1` means this computer, `27017` is the MongoDB port, and `fruits` is the database name. We use `.env` so settings (including passwords for hosted databases) stay out of the source code. It is already in `.gitignore`.

At the very top of `server.js`, add:

```js
const dotenv = require('dotenv');
dotenv.config();
const mongoose = require('mongoose');
```

After `const app = express();`, add:

```js
mongoose.connect(process.env.MONGODB_URI);

mongoose.connection.on('connected', () => {
  console.log('Connected to MongoDB');
});

mongoose.connection.on('error', (error) => {
  console.log('MongoDB connection error:', error.message);
});
```

`dotenv.config()` loads the values from `.env`. `process.env.MONGODB_URI` gives us the connection string. `mongoose.connect()` starts the connection. The callback runs when a connection is established. This connection code is a reusable pattern; we do not need to understand every internal detail today.

Run `nodemon server.js` again. Wait until the terminal says `Connected to MongoDB` before testing database routes. If it does not connect, stop and check the database service and `.env`.

Open Compass and connect to `mongodb://127.0.0.1:27017`. We may not see the `fruits` database until the first fruit is written. Connecting does not create a fruit, and our array is still being used.

🎓 **You Do:** Identify the connection string for an application named `appointments` (do not change our current one). Explain the difference between the server's port and MongoDB's port.
