# Updating/Creating pages to a new branch on our GitHub

> **Note** This is only relevant to those who are members of the Wiki Contributors team, for those who are not, check [here](test).

If you already have your own PR open, or would like to contribute something to someone else's PR, check [this](test) tutorial out.


## Updating page content

Hello fellow team members! Whether you are just joining us and are new to GitHub, or would just like a quick refresher, I hope to show you how to contribute to the project in a simple to understand way. In this case, I will be showing you how to make your changes and then create a new branch in which you can then create a Pull Request (PR) with, as well as how to create a new page. 

## Updating an existing page

> I will be using the Builders page as an example here (Found at workers/builder.md)

1. We start by going to the main page of our repo [here](https://github.com/ldtteam/MinecoloniesWiki). From there you can browse through the various folders for the page you want to edit (currently workers, tutorials, installation and buildings at the time of making this tutorial).

2. Upon opening the page you will be met with a preview of what the page currently looks like. To edit the page, look towards the top of the page to the right where you will find this:

![Page Options](https://i.gyazo.com/8b4a57e4ef76ec826e34eb73dfff6e58.png)

Click on the pencil icon and this will take you to the editing page. At the top you will find something akin to `MinecoloniesWiki/workers/builder.md`, this is the title of the page, in most cases with an existing page it won't be neccessary to change this, but the option is there.

Below that is where you actually edit the page, which is formatted using Markdown (There is a nice 'tutorial' on Markdown [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)). There is also a button at the top, just below the title, where you can preview your changes before committing them to a branch.

3. Once you have made your changes and are happy with them, you can scroll down where you will find something like this:

![Commit](https://i.gyazo.com/da1b0c482b5eb882062ed8898dd294ad.png)

Firstly where it says `Update builder.md` is where you give a brief description of what you have changed (The characters here are 'limited' to 50 meaning you **can** go over this, but it's not recommended). This is where the larger box comes in, which will allow you to add extra information about your Commit should you choose to do so.

Below that you'll see two options, in your case `Commit directly to the master branch` will be greyed out, just leaving `Create a new branch for this commit...` With a text box below, this is the name of the branch to put the commit into. By default you will find it is filled with `username-patch-patchnumber`, this will put the commits in your own repository, after creating one (patch number would depend how many patch branches you have in your own repository). 

Having them in your own repository is not a bad thing, but in this case you will want to change this. Name it something such as `update/pagename-page` or `rework/pagename-page` etc, just as long as it is relevant to the changes being made. After this, you can click `Propose file change`

4. After clicking that button, it will take you to a new page in which you will open a Pull Request. One of the first things you will see is a section at the top with two dropdowns, the left should say `base: master` and the right `compare:newbranchname` this part is fine, there shouldn't be a need to change this.

Below that you find more text boxes, the top one is where you can give a title to the PR, briefly mentioning what the PR will change. Then the larger text box is for you to give a more extended description or breakdown of what is changed. After filling these in, you can click the `Create pull request` button.

5. Once that is done, it will take you to the PR, at this point you can sit back and relax, one of the Administrators of the repository will review the changes that you have made and let you know if something needs changing, or if everything is good, if all is good they will merge it into the main branch and that will be job done!

## Creating pages

> In this example I will be creating the page levels.md at general/levels.md

1. We start by going to the main page of our repo [here](https://github.com/ldtteam/MinecoloniesWiki).

2. From there you can navigate to the folder where you would like to create the file, and at the top left you will find the following 

![File Options](https://i.gyazo.com/198acbe1ecca99e362b716380fd9f525.png) 

Click Create new file. At the top you will now find something akin to this:

![Page Title](https://i.gyazo.com/4c95bc6b77e83c1d64e8389d5d2c3695.png)

This is where you put the name of the page, with the file extension. So for my example I will put in `levels.md`. From there, just add the content you want.

3. From this point on you can follow steps 3-5 above!