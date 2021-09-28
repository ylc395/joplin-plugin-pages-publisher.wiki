_Before you start to create custom theme, I recommend strongly to read the tutorial in [User Guide](./User-Guide) to know what Joplin Pages Publisher can do._

# Learn By Doing

## Step 0: Create theme directory and files

Create a directory under `themes` directory(you can find its path in "How to create custom theme?" modal), and create a `config.json` file there.

## Step 1: Define some pages

In `config.json`, add a `pages` field. For example:

```
{
  "pages": {
    "index" : [],
    "article: [],
    "archives: [],
    "about": []
  }
}
```

This tells Joplin Pages Publisher that there are 4 types of pages in our site.

## Step 2: Write templates for pages

Create a directory named `templates`. Then create four template file there:

index.ejs:

```ejs
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Homepage</title>
  </head>
  <body>
    <h1>Hello, Welcome to my site.</h1>
    <ul>
      <li><a href="/archives">Archives</a></li>
      <li><a href="/about">About</a></li>
    <ul>
  </body>
</html>

```
