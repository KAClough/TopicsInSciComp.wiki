In order to get the coding environment that we want, with packages like git, we need to use a virtual environment. This allows us to make a container for all the things we need that we can then activate, without installing them more widely in your home directory, or the network. Because this is quite a safe thing to do, even the QMUL conda environment allows it. 

_Whilst here we will use `conda` because that is what is installed on the lab computers, it is more common in practise to use the python environment commands and `pip install` to install the packages as detailed [here](https://docs.python.org/3/tutorial/venv.html). There are many, many ways to install packages (see below), so knowing the `conda` method will be a useful introduction but just be aware that it is not a universal standard._

![](https://imgs.xkcd.com/comics/universal_install_script.png)

To set up a virtual environment we will need to use the _command line_, which is accessed via a _terminal_.

## Accessing the command line via the terminal

In this course you should only need the command line to setup environments, navigate the directories and open the jupyter notebook, so you do not need to know the terminal commands in detail. 

If you are now asking yourself "what is a command line?" or "where do I find this thing called a terminal?", don't worry, there are instructions below. Basically a command line is a more basic (but also more powerful) way of [telling the computer what to do](https://www.youtube.com/watch?v=QpWhugUmV5U). A list of the main commands is [[here|https://www.codecademy.com/article/command-line-commands]].

**Note that the QMUL Lab computers and AppsAnywhere interface automatically open a windows prompt, and not a linux one. For this reason, many of the commands you find online will not work.
For example, in linux, you use `ls` to list the files in the directory, whereas in windows it is `dir`. Google is going to be your friend here - for example, try googling "how to list directories in windows terminal". I don't recommend getting too familiar with the windows commands since in any sensible software development environment you would use a linux terminal (including on Macs). The following should be enough: `mkdir` (make a new directory) `dir` (list the directories) `cd` (change directory, note `cd ..` takes you up a level) `rd` (remove directory - be careful with this one!), `mv`, hold Control and press c to kill the process running in a terminal.**

### Opening a terminal on Campus computers



### Opening a terminal off campus via AppsAnywhere



### Opening a terminal on your own computer

Because I don't know what operating system you are using, you need to look at the instructions  [[here|https://www.ionos.co.uk/help/email/troubleshooting-mail-basicmail-business/access-the-command-prompt-or-terminal]]. Usually you can just search for "terminal" in the applications menu and click on it.

## Setting p the virtual environment

### Create an environment called `myenv`

In the terminal, type the following to set up the environment with all the dependencies we need:

```
conda config --add channels conda-forge
```
then
```
conda config --set channel_priority flexible
```
then
```
conda create -n myenv scipy numpy jupyter git
```
There may be a lot of output and it may take a while to complete, and complain about conflicts that it needs to check - just leave it and be patient. If it asks if you want to install some packages, type `y` for yes. If you get an angry pop up window asking if you want to execute python, you can just click `no`.

You can check it worked by doing 
```
conda info --envs
```
and seeing that `myenv` is now listed.

### Activate your environment

Activating environments is essential to making the software in the environments work. Activation entails two primary functions: adding entries to your `PATH` (where the computer looks for libraries and code) for the environment and running any activation scripts that the environment may contain. 

To activate your environment simply type:
```
conda activate myenv
```

The terminal prompt will now look like `(myenv) G:/>`. You will need to activate the environment every time you log in and start work.

To deactivate just type
```
conda deactivate
```

### Check it has worked

You should now be able to use all of the packages that were installed, in particular git, which was not in the standard anaconda installation. 

To check this type:
```
git -v
```
You should see something like `git version 2.42.0.windows.1` that indicates it now recognises the command.

You can also try opening a Jupyter notebook as in [[Getting started with Jupyter Notebooks and Python|Getting started with Jupyter Notebooks and Python]].

### Remove the environment and start again

If all goes horribly wrong and you want to start again, or when this course ends and you want to tidy up the workspace, you can simply remove the environment completely by typing:
```
conda remove --name myenv --all
```
and check it worked by doing 
```
conda info --envs
```
which should not return the `myenv` any more.