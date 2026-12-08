<h1>
  <span class="headline">Fruits - Part 2</span>
  <span class="subhead">Build the Fruit Show Page</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to read one document using a URL parameter and its unique ID.

## Problem: We can see all fruits, but we cannot open one fruit's details

What if we have two fruits named Mango? A name is not a reliable identifier. MongoDB gives each document its own `_id`.

In the Index view, replace the heading inside the `forEach`:

```html
<h2><a href="/fruits/<%= fruit._id %>"><%= fruit.name %></a></h2>
```

Hover over the link and notice the URL. Each fruit has a different ID. Add the **Show** route **below** `GET /fruits/new` so Express does not mistake `new` for an ID.

First test the URL parameter:

```js
app.get('/fruits/:fruitId', (req, res) => {
  res.send(req.params.fruitId);
});
```

Click a fruit. Compare the value in the browser with the document's `_id` in Compass.

Now replace the Show route:

```js
app.get('/fruits/:fruitId', async (req, res) => {
  const fruit = await Fruit.findById(req.params.fruitId);
  res.render('fruits/show.ejs', { fruit: fruit });
});
```

`Fruit.findById()` finds one document using its ID. `Fruit.find({})` returns a list; `Fruit.findById()` returns one document (or `null` if no document exists).

```bash
touch views/fruits/show.ejs
```

```html
<!-- views/fruits/show.ejs -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title><%= fruit.name %></title>
  <link rel="stylesheet" href="/style.css">
</head>
<body>
  <%- include('../partials/nav.ejs') %>
  <h1><%= fruit.name %></h1>
  <img class="fruit-photo" src="<%= fruit.image %>" alt="<%= fruit.name %>">
  <% if (fruit.isReadyToEat) { %>
    <p>This fruit is ready to eat!</p>
  <% } else { %>
    <p>This fruit is not ready to eat yet.</p>
  <% } %>
  <a href="/fruits">Back to All Fruits</a>
</body>
</html>
```

Add to `public/style.css`:

```css
.fruit-photo {
  width: 360px;
  height: 260px;
  object-fit: cover;
}
```

🎓 **You Do:** Create two fruits with the same name but different readiness. Open each from the Index page. Compare their URLs and check the different messages. How would an online store use a Show route for products?

For now, follow valid links from the Index page. Handling invalid IDs and missing documents will be covered with error handling.
