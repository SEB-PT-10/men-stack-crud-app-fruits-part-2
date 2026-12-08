<h1>
  <span class="headline">Fruits - Part 2</span>
  <span class="subhead">Setup</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to verify the Part 1 app before adding a database.

## Continue the Part 1 application

Open the **student app** you built in Part 1, named `men-stack-crud-app-fruits`. Keep using this same application repository across all three parts.

From your lectures folder:

```bash
cd men-stack-crud-app-fruits
code .
nodemon server.js
```

If nodemon is already running for this app, keep that process running instead of starting a second one.

## Confirm the starting point

| File or feature | Expected behavior |
| --- | --- |
| `views/home.ejs` and `views/partials/nav.ejs` | The homepage and navigation appear |
| `public/style.css` | Styles load through `express.static('public')` and `/style.css` |
| `views/fruits/new.ejs` | The form submits name, image and readiness |
| `server.js` | The POST route converts readiness to a Boolean and pushes into `fruits` |
| `views/fruits/index.ejs` | The Index page shows the array's fruits and photos |

Visit `/fruits/new`, add a fruit, and confirm the redirect shows it on `/fruits`.

🎓 **You Do:** Type `rs` in the running nodemon terminal and press Enter. Refresh `/fruits`. Confirm that the array is empty again. This is the problem we will solve in Part 2.

## Prepare for the next section

Keep the existing array, forms and stylesheet. We will change the storage code one route at a time.

MongoDB and Mongoose will be introduced in the following sections. [Local MongoDB Setup](../use-mongodb-locally/README.md) is available if your instructor has not already prepared MongoDB Community Server and Compass.
