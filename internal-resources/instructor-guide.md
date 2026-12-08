# Instructor Guide - Part 2

## Starting point and pacing

The completed Part 1 app, EJS conditionals and async/await basics. This is students' first use of MongoDB and Mongoose.

Use the Part 1 app as the starting point. MongoDB Community Server and Compass can be installed before class using the setup support page. Introduce the database vocabulary after recalling the array restart experiment. Keep the array until the Index route has been changed. First inspect the saved document in Compass, then change Index to read the database. Use rs to prove the records survive a restart. Two fruits with the same name help demonstrate why Show uses _id. Leave editing, deleting and method override for Part 3.

The config contains about 87 minutes of content and practice. Treat this as an estimate and allow extra time for troubleshooting and breaks.

## Consistent teaching choices

Use `nodemon server.js`, matching Intro to Express. Nodemon should already be installed. JavaScript changes trigger a server restart; EJS and CSS changes usually only need a browser refresh. Use `rs` in the running nodemon terminal for deliberate restart checks.

Keep `.ejs` in every `res.render()` call. Express selects EJS from that extension, so the lesson does not configure a default view engine.

Use one student app across all three parts. Keep code explicit, retain the navbar partial students already know, and add CSS gradually. Fruit photos remain URL strings. Test the photo links before class; the photo bank includes a download fallback.

## Repository notes

This folder is the complete curriculum source for `men-stack-crud-app-fruits-part-2`. Its README, both course landing pages and both course entries in `internal-resources/data/config.json` contain this part's lesson sequence only. The metadata structure and curriculum maintenance files are retained from the supplied lesson.

The included page layout uses the existing General Assembly curriculum assets. Preserve the usual curriculum hosting setup when publishing these repos. The Markdown files can also be read directly.
