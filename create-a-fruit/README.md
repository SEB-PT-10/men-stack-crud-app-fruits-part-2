<h1>
  <span class="headline">Fruits - Part 2</span>
  <span class="subhead">Save a Fruit in MongoDB</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to replace array storage with a Mongoose create operation.

## Problem: We have a model, but we are still saving fruits in memory

Look at the Create route. Most of it can stay the same. We only need to change where we store the object.

Before:

```js
fruits.push(req.body);
```

After:

```js
await Fruit.create(req.body);
```

`Fruit.create()` sends a request to MongoDB to create a new fruit document. Database operations take time, so we use `await`. A function that uses `await` must be marked `async` here. We wait before responding so that we do not tell the user we saved something before MongoDB finishes.

Replace the entire Create route:

```js
app.post('/fruits', async (req, res) => {
  if (req.body.isReadyToEat === 'on') {
    req.body.isReadyToEat = true;
  } else {
    req.body.isReadyToEat = false;
  }

  const createdFruit = await Fruit.create(req.body);
  console.log(createdFruit);
  res.redirect('/fruits');
});
```

At this point, we have not changed the Index route. Keep the temporary array for one more step.

## Check the database

Save your changes and let nodemon restart. Add a mango through the form. The list will still look empty! But check your terminal and Compass. Open the `fruits` database, then the `fruits` collection. Refresh Compass if necessary. You should see a document containing `name`, `image`, `isReadyToEat` and `_id` (Mongoose may also include `__v`, which we can ignore for now).

🎓 **You Do:** Add another fruit. Check that it has a different `_id`. Type `rs` in the running nodemon terminal and press Enter to restart your Express server. Refresh Compass. Are the documents still there?

We solved the problem of losing data! Our next problem is that the page is still reading from the old array.
