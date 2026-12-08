<h1>
  <span class="headline">Fruits - Part 2</span>
  <span class="subhead">Build the Fruit Show Page</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to use a URL parameter to find one fruit and display its details.

## Give each fruit its own page

Our Index page displays all our fruits. Now we want users to click a fruit and open a page showing its details.

Two fruits can have the same name, but each document has its own unique `_id`. We can use that ID to create a different URL for each fruit.

## 🎓 You Do 1: Build the Links, Route, and Page

Think back to our [EJS lesson](https://ga-curriculum.github.io/ejs/adding-a-show-route/). We created links with different values in their URLs, then used one dynamic route to handle those requests.

Use that same pattern here.

### Your challenge

1. In `views/fruits/index.ejs`, turn each fruit’s name into a link. Its URL should contain `/fruits/` followed by that fruit’s `_id`.
2. Create `views/fruits/show.ejs`.
3. Add the usual HTML boilerplate, our navigation partial, and the `/style.css` stylesheet.
4. Give the page a title and heading of **Fruit Details**.
5. Add a **Back to All Fruits** link that takes users to `/fruits`.
6. In `server.js`, write one dynamic GET route that renders this page. Name the URL parameter `fruitId`.

> 💡 Place the Show route **below** `GET /fruits/new`. Otherwise, Express could treat `new` as the value of your URL parameter.

Keep the page simple at this stage. We will add the selected fruit’s information later.

**Check your work:** Click two different fruits from the Index page. Both links should open your Fruit Details page, but the URLs should contain different IDs. Confirm that the navigation, stylesheet, and back link work.

<details>
<summary><strong>💡 View solution</strong></summary>

<hr>

<p>In <code>views/fruits/index.ejs</code>, replace the heading inside your existing loop:</p>

<pre><code class="language-html">&lt;h2&gt;
  &lt;a href="/fruits/&lt;%= fruit._id %&gt;"&gt;&lt;%= fruit.name %&gt;&lt;/a&gt;
&lt;/h2&gt;</code></pre>

<p>Create the Show view:</p>

<pre><code class="language-bash">touch views/fruits/show.ejs</code></pre>

<p>In <code>views/fruits/show.ejs</code>:</p>

<pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html lang="en"&gt;
&lt;head&gt;
  &lt;meta charset="UTF-8"&gt;
  &lt;meta name="viewport" content="width=device-width, initial-scale=1.0"&gt;
  &lt;title&gt;Fruit Details&lt;/title&gt;
  &lt;link rel="stylesheet" href="/style.css"&gt;
&lt;/head&gt;
&lt;body&gt;
  &lt;%- include('../partials/nav.ejs') %&gt;
  &lt;h1&gt;Fruit Details&lt;/h1&gt;
  &lt;a href="/fruits"&gt;Back to All Fruits&lt;/a&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

<p>In <code>server.js</code>, below the New route:</p>

<pre><code class="language-javascript">app.get('/fruits/:fruitId', (req, res) =&gt; {
  res.render('fruits/show.ejs')
})</code></pre>

<p>The <code>:fruitId</code> part allows this route to match different fruit IDs. One route displays the same EJS template for each matching URL.</p>

<hr>

</details>

## Find the selected fruit

Our links now contain unique IDs, but the Show page still displays the same heading for every fruit.

We need to find the document that matches the ID in the URL.

Previously, we used `Fruit.find({})` to retrieve an array of fruit documents. Mongoose also gives us:

```js
let fruitId = '507f1f77bcf86cd799439011'

Fruit.findById(fruitId) // passing an id variable
```

This method searches for one document with a matching `_id`. The argument should be the **ID value** of the fruit we want.

When we await this operation, we get one document, or `null` if no document matches.

## 🎓 You Do 2: Find and Inspect the Fruit

Update your existing Show route to find the fruit selected by the user.

### Your challenge

1. Use the `Fruit` model and its `findById()` method.
2. Get the ID from the current request’s URL. Avoid typing a particular fruit’s ID directly into your code.
3. Wait for the database operation, using the pattern from our earlier database routes.
4. Store the result in a variable named `foundFruit`.
5. Log `foundFruit` in the terminal.
6. Keep rendering the simple Show page from the first challenge.

> 💡 Look back at how we accessed values from dynamic URLs in our Express lesson. The name you gave the URL parameter matters!

**Check your work:** Open two different fruits from the Index page. Each request should log the matching fruit document in the terminal. Compare its `_id` with the ID in the browser’s address bar.

The page will still say **Fruit Details** for now.

<details>
<summary><strong>💡 View solution</strong></summary>

<hr>

<p>Update your existing Show route:</p>

<pre><code class="language-javascript">app.get('/fruits/:fruitId', async (req, res) =&gt; {
  const foundFruit = await Fruit.findById(req.params.fruitId)
  console.log(foundFruit)

  res.render('fruits/show.ejs')
})</code></pre>

<p><code>req.params.fruitId</code> contains the value from the <code>:fruitId</code> part of the URL. We pass that value to <code>Fruit.findById()</code>.</p>

<p><code>await</code> waits for the database result. The route callback uses <code>async</code> so we can use <code>await</code> inside it.</p>

<p><code>foundFruit</code> contains the document we found.</p>

<hr>

</details>

## 🎓 You Do 3: Display the Fruit’s Details

We can now find the selected fruit and see it in the terminal. Complete the Show page so our users can see it too.

Think back to how we passed our fruits array to the Index view using a **locals object**.

### Your challenge

1. Update `res.render()` to pass `foundFruit` to the Show view. Make it available in EJS under the name `fruit`.
2. Replace the page title and heading with the fruit’s name.
3. Display the fruit’s image. Use its name as the image’s `alt` text.
4. Use an EJS `if/else` statement to display the correct message:
   - When `isReadyToEat` is `true`: **This fruit is ready to eat!**
   - Otherwise: **This fruit is not ready to eat yet.**
5. Keep the navigation partial and **Back to All Fruits** link.

> 💡 Review which EJS tags run JavaScript and which tags insert a value into the HTML.

### Keep the image size consistent

Give your image the class `fruit-photo`.

Add this rule to `public/style.css`:

```css
.fruit-photo {
  width: 360px;
  height: 260px;
  object-fit: cover;
}
```

**Check your work:** Create two fruits with the same name but different readiness. Open each from the Index page. Confirm that they have different URLs and display different readiness messages.

<details>
<summary><strong>💡 View solution</strong></summary>

<hr>

<p>Update the Show route to pass the found document to EJS:</p>

<pre><code class="language-javascript">app.get('/fruits/:fruitId', async (req, res) =&gt; {
  const foundFruit = await Fruit.findById(req.params.fruitId)
  console.log(foundFruit)

  res.render('fruits/show.ejs', { fruit: foundFruit })
})</code></pre>

<p>In the locals object, <code>fruit</code> is the name available in our EJS file. <code>foundFruit</code> is the document we are passing from the route.</p>

<p>Complete <code>views/fruits/show.ejs</code>:</p>

<pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html lang="en"&gt;
&lt;head&gt;
  &lt;meta charset="UTF-8"&gt;
  &lt;meta name="viewport" content="width=device-width, initial-scale=1.0"&gt;
  &lt;title&gt;&lt;%= fruit.name %&gt;&lt;/title&gt;
  &lt;link rel="stylesheet" href="/style.css"&gt;
&lt;/head&gt;
&lt;body&gt;
  &lt;%- include('../partials/nav.ejs') %&gt;

  &lt;h1&gt;&lt;%= fruit.name %&gt;&lt;/h1&gt;

  &lt;img class="fruit-photo" src="&lt;%= fruit.image %&gt;" alt="&lt;%= fruit.name %&gt;"&gt;

  &lt;% if (fruit.isReadyToEat) { %&gt;
    &lt;p&gt;This fruit is ready to eat!&lt;/p&gt;
  &lt;% } else { %&gt;
    &lt;p&gt;This fruit is not ready to eat yet.&lt;/p&gt;
  &lt;% } %&gt;

  &lt;a href="/fruits"&gt;Back to All Fruits&lt;/a&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

<hr>

</details>

For now, follow valid links from the Index page. We will handle invalid IDs and missing documents in our error-handling lesson.