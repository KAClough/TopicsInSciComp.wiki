Make a new branch to develop a feature or fix some bug without messing up the main branch:

    git branch <newbranchname>

But you are not yet *in* the new branch, so now check it out:

    git checkout <newbranchname>

Having made changes, add them all (or just specific files) so they are ready to be committed:

    git add --all

    git add <specificfilenameorfolder>

Now you actually need to commit them too, adding isn't enough, and it is good to label them with a useful message for future you (e.g. "Code currently broken, was trying to fix integration but it did not work"):

    git commit -m "<Some useful commit message>"

![](https://imgs.xkcd.com/comics/git_commit.png)

Push to the origin so you can see it using the internet browser and it is saved forever: 

    git push origin <newbranchname>

I usually use the web interface to do merging between branches or other more complicated things, because it shows you the changes in a nice readable interface.