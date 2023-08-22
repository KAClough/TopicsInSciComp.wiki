The basic purpose of git is to allow you to save all your changes to a code so you can go back and see where you screwed up when things don't work or revert to an earlier version that is functional and try again. In a collaboration, it allows you to see where _other people_ screwed up, and blame them (GitHub really has a `blame` button).

Note that Git is the version control system that lets you manage and keep track of your source code history, whereas GitHub is a cloud-based hosting service that lets you manage Git repositories - there are other options for the latter such as BitBucket, but all use Git. This isn't really important, but software developers think it is, so I have to tell you.

A complete but far too comprehensive guide to git is [[here|https://www.tutorialspoint.com/git/git_quick_guide.htm]] (someone has labelled it a "git quick guide", without even a hint of irony).

As a result I have written the following unofficial Git guide. This is a simpler but more inaccurate git guide to get you going. Apologies to git purists.

![](https://imgs.xkcd.com/comics/git.png)

In the spirit of [[xkcd | https://xkcd.com/1597]], after getting [[setup | https://docs.github.com/en/get-started/quickstart/set-up-git]] and [[forking the repository I want to work on | https://docs.github.com/en/get-started/quickstart/fork-a-repo]] the commands I have memorised are:

Clone repository:

    git clone <https path copied from the git webpage using the green code button>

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

PRO TIP: Do not wait until code is working to push it to the origin, otherwise you will probably push once a month and end up losing stuff that could have been useful. I push at the end of _every session_ in which I code and I then **go and check the comparison of the commit to the old code in the web browser** so that I see if I accidentally deleted anything (this is a real thing that happens more often than you would think). Somehow seeing it in the web browser makes mistakes more obvious. This takes about 5 minutes each time but probably saves me an hour of debugging or more at a later date. Always be kind to future you.