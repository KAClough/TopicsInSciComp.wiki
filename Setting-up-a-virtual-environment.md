In order to get the coding environment that we want, with packages like git, numpy and scipy, we need to use a virtual environment. This allows us to make a container for all the things we need that we can then activate, without installing them more widely in your home directory, or the network. Because this is quite a safe thing to do, even the QMUL conda environment allows it. 

_Here we will use `conda` because that is what is installed on the lab computers, but it is more common in practise to use the python environment commands and `pip install` to install the packages as detailed [here](https://docs.python.org/3/tutorial/venv.html). There are many, many ways to install packages (see below), so knowing the `conda` method will be a useful introduction but just be aware that it is not a universal standard._

![](https://imgs.xkcd.com/comics/universal_install_script.png)

To set up a virtual environment we will need to use the _command line_, which is accessed via a _terminal_.

## Accessing the command line via the terminal

In this course you should only need the command line to setup environments, navigate the directories and open the Jupyter notebook, so you do not need to know the terminal commands in detail. 

If you are now asking yourself "what is a command line?" or "where do I find this thing called a terminal?", don't worry, there are instructions below. Basically a command line is a more basic (but also more powerful) way of [telling the computer what to do](https://www.youtube.com/watch?v=QpWhugUmV5U). A list of the main commands is [[here|https://www.codecademy.com/article/command-line-commands]].

_Note that the QMUL Lab computers and AppsAnywhere interface automatically open a windows prompt, and not a linux one. For this reason, many of the commands you find online will not work.
For example, in linux, you use `ls` to list the files in the directory, whereas in windows it is `dir`. Google is going to be your friend here - for example, try googling "how to list directories in windows terminal". I don't recommend getting too familiar with the windows commands since in any sensible software development environment you would use a linux terminal (including on Macs). The following should be enough: `mkdir` (make a new directory) `dir` (list the directories) `cd` (change directory, note `cd ..` takes you up a level) `rd` (remove directory - be careful with this one!), `mv` (to move a file). If all else fails the nuclear option is to hold Control and press c to kill the process running in a terminal._

### Opening a terminal on Campus computers

The computer labs provide an installation of Anaconda which is a package manager for python, and it can be used to open a terminal:

1. Load the shortcut called Python_3.9, or use the 'anaconda prompt' (these can be found by searching for them in the Start menu). A terminal window will open. 



2. Create a folder named MTH739 in the `G:\` drive, by typing the command `mkdir MTH739` at the terminal prompt.

3. Run the command `jupyter notebook` (be careful with the spelling!).

The Jupyter interface will then open in a new tab on your default web browser, and you will be able to see the folder you just made.

Each subsequent time you wish to run Jupyter Notebook, you can simply follow steps 1 and 3 above.

## Running Jupyter Notebook at Home

A Queen Mary online software server is available at [appsanywhere.qmul.ac.uk](https://appsanywhere.qmul.ac.uk). You can access it via VMware Horizon (webinterface or downloaded client). One benefit is that your files will be stored online so that you can easily access these from the Campus computer labs. Once you have started AppsAnywhere, you can access it by clicking on the Python 3.9 tile:

<img width="140" alt="image" src="https://github.com/KAClough/TopicsInSciComp/assets/22890069/df659263-0713-4341-b901-5cec24ff4907">

and you can then run the command `jupyter notebook` in the terminal window that will open up, as on Campus.

## Installing Jupyter Notebook on your own computer

Anaconda provides an installation including Python 3 and Jupyter Notebooks (and many other things) that runs on Windows, Linux, and MacOS. If you find it convenient to work on your own laptop you are welcome to try to install [Anaconda](http://www.anaconda.com/download/) on your own. Please make sure you use the latest Python 3 version available.

If you have a Windows machine I strongly suggest that you first [install Linux on Windows with WSL](https://learn.microsoft.com/en-us/windows/wsl/install), so that you can use the linux terminal as nature intended. This will also make the installation of SageMath easier later on.

Once Anaconda is installed you can open a terminal and type `jupyter notebook` as above. If you aren't sure how to get to a terminal on your machine, see the instructions  [[here|https://www.ionos.co.uk/help/email/troubleshooting-mail-basicmail-business/access-the-command-prompt-or-terminal]].

Note that the School of Mathematical Sciences does not provide support for your own installation, but it is relatively straightforward (at least on Macs!), so I suggest you give it a try and if it fails revert to the above QMUL options.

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