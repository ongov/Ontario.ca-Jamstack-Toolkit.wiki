The toolkit includes a command line tool to make it easier to start building a new application and perform other development-related functions.

After installation, you can run the command `node jam-on.mjs new` from a terminal in the installation folder. This will:

- delete any local `.git` folder to remove the version control history
- remove various example files
- prompt you for the English and French-side subfolders to use for your app, create starter files based on your answers, and update the site configuration in other places

You can then use `git init` and make initial commit.