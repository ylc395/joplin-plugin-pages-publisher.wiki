Joplin Pages Publisher is really easy to use. Just follow these **6 steps(within 5 minutes)**:

# Guide
## Step 0: Github ready
Get a Github account, and [create a repository](https://github.com/new) named `username.github.io`, where `username` is your username on GitHub.

![](https://pages.github.com/images/user-repo.png)

Then, [generate a Github token](https://github.com/settings/tokens)(For common users, scope `public_repo` is enough), and copy it to Joplin Setting Panel of Pages Publisher.

![](./screenshots/token-setting.png)

Related Github docs about token(If you are concerned):

+ [Github Official Guide of Github Token](https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token])
+ [which scope(s) should I provide to this token?](https://docs.github.com/en/developers/apps/building-oauth-apps/scopes-for-oauth-apps#available-scopes)

## Step 1: Open this plugin's UI
Joplin -> Menu -> Tools -> Open Pages Publisher, to open this plugin's UI.

![](./screenshots/open-in-menu.png)

 Now you can see four tabs on top: 

1. Site
2. Pages
3. Articles
4. Github

![](./screenshots/four-tabs.png)
## Step 2: Set up _Site_
In Site panel, you can define some global data and behavior for you site.

The _Theme_ is the most important configuration item. A _theme_ is a set of pages' templates and configuration. There is a built-in available theme named "Default". Creating you own theme is possible, but in this guide, we'll use the Default theme.

Within the Default theme, `Site Name` field is required. Fill it and save Site configuration.

![](./screenshots/site-panel.png)

## Step 3: Set up _Pages_
In Pages panel, we see four pages in list. This means there will be four types of page in our site, defined by the Default theme.

![](./screenshots/pages-panel.png)

These four pages are all customizable, which means we can define some data or behavior for that page. Please customize them one by one, as you like.

## Step 4: Add some _Articles_
In Articles panel, You can search some Joplin notes and add them to _Published_ area. Notes in Published area will be transformed to HTML documents, using the template defined by theme.

![](./screenshots/articles-panel.png)

## Step 5: Set up _Github_ inforamtion
In Github panel, fill in your github information. For common users, User Name and Email will be enough.

![](./screenshots/github-panel.png)

## Step 6: Generate site and Publish
Click _Generate_ button, all necessary files of your site will be generated. And then click _Publish_ button, they will be pushed into your Github repository. 

Congratulation, Your Github Pages website is ready now!

# Q&A
**Q: Does this plugin support extended Markdown syntaxes in my notes?**

A: Yes. This plugin will respect all extended Markdown syntaxes enabled in Joplin Setting.

**Q: Does this plugin support transforming Joplin Markdown Link?**

A: Yes. But linked notes must be published articles, too.

**Q: What should I do if I have already got an existing `username.github.io` repository?**

A: You need do nothing special, just fill your Github information as usual. Attention: default target branch of Page Publisher is `main`, if your existing repository are using non-main branch(for example, `master`), you should set the right target branch in this plugin. 


**Q: Does this plugin use something like `git push -f`, which will mess up my commit history?**

A: No. No `git push -f` is used. 


**Q: I'm in China and Publishing failed!**

A: Retry several times, or use a network proxy to connect to Github.


# Further reading

[How to create a custom theme](./How-to-create-a-custom-theme)

