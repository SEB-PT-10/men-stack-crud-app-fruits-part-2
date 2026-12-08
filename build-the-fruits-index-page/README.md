<h1>
  <span class="headline">Fruits - Part 2</span>
  <span class="subhead">Read Fruits from MongoDB</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to retrieve stored documents and render the existing Index page.

## Problem: We save to MongoDB, but the Index still reads from the array

Before, we passed our JavaScript array to EJS. Now we need to get an array of documents from the database.

Replace the Index route:

```js
app.get('/fruits', async (req, res) => {
  const allFruits = await Fruit.find({});
  console.log(allFruits);
  res.render('fruits/index.ejs', { fruits: allFruits });
});
```

`Fruit.find({})` finds all the fruit documents. The empty object means we have not specified a filter. Notice that the name passed to EJS is still `fruits`. The EJS file does not need to change!

Remove the temporary `const fruits = [];` line from `server.js`. We no longer need it. Save your changes, let nodemon restart, then visit `/fruits`. The fruits saved in Compass should now be visible. Refreshing or restarting the Express server should no longer lose the data.

## Handle an empty list

In `views/fruits/index.ejs`, just above the grid, add:

```html
<% if (fruits.length === 0) { %>
  <p>No fruits yet. <a href="/fruits/new">Add your first fruit!</a></p>
<% } %>
```

The same pattern works for order history, a property listings website or a task manager. The view displays information; the route retrieves information from the database.

🎓 **You Do:** Add a third fruit using a photo link. Type `rs` in the running nodemon terminal, press Enter and refresh the browser to prove it still appears. Compare the page with Compass. What changed in our Index route? What stayed the same in EJS?
