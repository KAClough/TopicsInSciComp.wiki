In order to get the coding environment that we want, with packages like git and sagemath, we need to use a virtual environment. This allows us to make a container for all the things we need that we can then activate, without installing them more widely in your home directory, or the network. Because this is quite a safe thing to do, even the QMUL conda environment allows it. 

To do this we will need to use the command line.

## Command line

In this course you should only need the command line to setup environments, navigate the directories and open the jupyter notebook, so you do not need to know the terminal commands in detail. 

If you are now asking yourself "what is a command line?" or "where do I find this thing called a terminal?", you will want to see the instructions  [[here|https://www.ionos.co.uk/help/email/troubleshooting-mail-basicmail-business/access-the-command-prompt-or-terminal]] and a list of the main commands [[here|https://www.codecademy.com/article/command-line-commands]]. Basically a command line is a more basic (but also more powerful) way of [telling the computer what to do](https://www.youtube.com/watch?v=QpWhugUmV5U).

**Note that the QMUL Lab computers and AppsAnywhere interface automatically open a terminal when you click on the python3.8 button, but this is a windows prompt, and not a linux one. For this reason, many of the commands you find online will not work.**

For example, in linux, you use `ls` to list the files in the directory, whereas in windows it is `dir`. Google is going to be your friend here - for example, try googling "how to list directories in windows terminal".

I don't recommend getting too familiar with the windows commands since in any sensible software development environment you would use a linux terminal (including on Macs). The following should be enough: `mkdir` (make a new directory) `dir` (list the directories) `cd` (change directory, note `cd ..` takes you up a level) `rd` (remove directory - be careful with this one!), Hold Control and press c to kill the process running in a terminal. 

## Set up an environment called `myenv`

In the terminal, type the following to set up the environment with all the dependencies we need:

```
conda config --add channels conda-forge
```
then
```
conda config --set channel_priority strict
```
then
```
conda create -n myenv python=3.9 scipy numpy jupyter sage git
```
There may be a lot of output and it may take a while to complete, and complain about conflicts that it needs to check - just leave it and be patient. If it asks if you want to continue, type `y` for yes. If you get an angry pop up window asking if you want to execute python, you can just click `no`.

You can check it worked by doing 
```
conda info --envs
```
and seeing that `myenv` is now listed.

## Activate your environment

Activating environments is essential to making the software in the environments work. Activation entails two primary functions: adding entries to your `PATH` (where the computer looks for libraries and code) for the environment and running any activation scripts that the environment may contain. 

To activate your environment simply type:
```
conda activate myenv
```

## Check it has worked

You should now be able to use all of the packages that were installed, in particular git and sagemath, which were not in the standard anaconda installation. 

To check this type:
```
git
```
You should see something like `xxx` that indicates it now recognises the command.

Also try to open a sagemath jupyter notebook using the command
```
sage -jupyter notebook
```
Create a new SageMath notebook (click on `New` in the top right of the jupyter notebook interface, and select a SageMath notebook). In the prompt type
```
u = var('u')
diff(sin(u), u)
```
And shift-enter to execute. This should return `cos(u)`.

## Remove the environment and start again

If all goes horribly wrong and you want to start again, or when this course ends and you want to tidy up the workspace, you can simply remove the environment completely by typing:
```
conda remove --name myenv --all
```
and check it worked by doing 
```
conda info --envs
```
which should not return the `myenv` any more.