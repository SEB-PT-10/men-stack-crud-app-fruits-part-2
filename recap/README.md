<h1>
  <span class="headline">Fruits - Part 2</span>
  <span class="subhead">Part 2 Checkpoint</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to verify that the app saves and reads persistent fruit documents.

## Our routes so far

| Route | Method | URL | Database operation |
| --- | --- | --- | --- |
| Home | GET | `/` | None |
| New | GET | `/fruits/new` | None |
| Create | POST | `/fruits` | `Fruit.create(req.body)` |
| Index | GET | `/fruits` | `Fruit.find({})` |
| Show | GET | `/fruits/:fruitId` | `Fruit.findById(req.params.fruitId)` |

Keep the New route above the Show route so Express does not treat `new` as a fruit ID.

## 🎓 You Do: Check Part 2

1. Add two fruits with the same name and different readiness values.
2. Open each Show page. Confirm that their URLs have different IDs.
3. Check the name, image URL and Boolean value in Compass.
4. Type `rs` in the running nodemon terminal and press Enter.
5. Refresh `/fruits`. Confirm the fruits are still there and their links work.
6. Find the Create and Index routes in `server.js`. Explain which lines replaced `fruits.push()` and the temporary array.

## Ready for Part 3

Keep the same student app, `.env` and database. The app can create and read fruits. Part 3 adds deleting, editing and updating.
