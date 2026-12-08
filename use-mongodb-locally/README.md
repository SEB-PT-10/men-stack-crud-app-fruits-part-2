<h1>
  <span class="headline">Fruits - Part 2</span>
  <span class="subhead">Local MongoDB Setup</span>
</h1>

Use this only if MongoDB is not installed and running yet. The instructor may wish to complete this setup before class.

## Windows

1. Download MongoDB Community Server from the [official download page](https://www.mongodb.com/try/download/community). Choose the Windows MSI installer.
2. Choose Complete installation. Keep the option to install MongoDB as a service enabled. Install Compass if offered, or download it separately.
3. Open Windows Services, find MongoDB Server and check it is running.

## macOS

Follow the [MongoDB macOS installation instructions](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-os-x/) for a supported version using Homebrew. For example, if you install version 8.0:

```bash
brew tap mongodb/brew
brew install mongodb-community@8.0
brew services start mongodb-community@8.0
brew services list
```

If your installed version is different, use that version in the commands. See official instructions for current compatibility.

## Compass (both operating systems)

Install [MongoDB Compass](https://www.mongodb.com/try/download/compass) if needed. Open it and connect using `mongodb://127.0.0.1:27017`. Confirm the connection before continuing to the main lesson. The Fruits database appears after the app first writes data.

If connection fails, check that MongoDB Community Server (not just Compass) is installed and the service is running. On Windows start MongoDB from Services; on macOS check `brew services list`.

Return to [Connect to MongoDB](../use-mongoose-to-connect-to-mongodb/README.md).
