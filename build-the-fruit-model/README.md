<h1>
  <span class="headline">Fruits - Part 2</span>
  <span class="subhead">Build the Fruit Model</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to define a schema and export a Mongoose model.

## We need to describe the data we want to store

We already have fruit objects from our form data. A **schema** is like a blueprint - it describes the properties and data types the database will expect. A **model** gives us methods to create, find, update and delete documents in a collection.

```bash
mkdir models
touch models/fruit.js
```
> 💡 You will have a separate schema for each database collection.  Sometimes this means you will have multiple files inside the models folder.
 
```js
// models/fruit.js
const mongoose = require('mongoose')

const fruitSchema = new mongoose.Schema({
  name: String,
  image: String,
  isReadyToEat: Boolean
})

const Fruit = mongoose.model('Fruit', fruitSchema)

module.exports = Fruit
```

- `new mongoose.Schema()` defines the structure we expect. The capitalized `String` and `Boolean` describe types, not values.
- `mongoose.model()` creates the model. By default, Mongoose uses a lowercase plural collection name, so `Fruit` uses `fruits`.
- `module.exports` makes the model available to another JavaScript file.

MongoDB assigns a unique `_id` to each document. We will use it to identify individual fruits later.

Import the model near the other imports in `server.js`:

```js
const Fruit = require('./models/fruit.js')
```

Our schema has an `image` string, not a file. The database stores the URL. The browser will load the image when it sees the URL in an `<img>` element, exactly as it did with our array. Image uploads can come later.
