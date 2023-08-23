## Authenticating your identity via git

If you try to do anything to your repository that needs authentication, such as pushing changes to your fork, you will need to authenticate yourself. There are various ways to doing that, detailed [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github).

My personal preferred method is to use `https` access and [create a personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) because it works on most systems, even ones with firewalls.

Once you have a personal access token, you can enter it instead of your password when performing Git operations over HTTPS.

For example, to clone a repository on the command line you would enter the following git clone command. You would then be prompted to enter your username and password. When prompted for your password, enter your personal access token instead of a password.

```
G:/> git clone https://github.com/USERNAME/REPO.git
Username: YOUR_USERNAME
Password: YOUR_PERSONAL_ACCESS_TOKEN
```

# How to work in a git repo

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