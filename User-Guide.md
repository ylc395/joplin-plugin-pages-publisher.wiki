Joplin Pages Publisher is really easy to use. Just follow these steps:

# Guide
## Step 0: Github ready
Get a Github account, and [create a repository](https://github.com/new) named `username.github.io`, where `username` is your username on GitHub.

![](https://pages.github.com/images/user-repo.png)

Then, [generate a Github token](https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token), and copy it to Joplin Setting Panel of Pages Publisher.

![](./screenshots/token-setting.png)
## Step 1: Open this plugin's UI
Open Joplin, Menu -> Tools -> Open Pages Publisher, to open this plugin's UI. Now you can see four tabs on top: 

1. Site
2. Pages
3. Articles
4. Github

## Step 2: Set up _Site_
In Site panel, you can define some global data and behaviour for you site.

The _Theme_ is the most important configuration item. A _theme_ is a set of pages' templates and configuration. There is a built-in available theme named "Default". Creating you own theme is possible, but in this guide, we'll use the Default theme.

Within the Default theme, `Site Name` field is required. Fill it and save Site configuration.

## Step 3: Set up _Pages_
In Pages panel, we see four pages in list. This means there will be four types of page in our site, defined by the Default theme.

These four pages are all customizable, which means we can define some data or behaviour for that page. Please customize them one by one, as you like.

## Step 4: Add some _Articles_
In Articles panel, You can search some Joplin notes and add them to _Published_ area. Notes in Published area will be transormed to HTML documents, using the template defined by theme.

## Step 5: Set up _Github_ inforamtion
In Github panel, fill in your github information. For common users, User Name and Email will be enough.

## Step 6: Generate site and Publish
Click _Generate_ button, all necessary files of your site will be generated. And then click _Publish_ button, they will be pushed into your github repository. 

congratulation, Your Github Pages website is ready now!