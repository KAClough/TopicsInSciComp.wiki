In order to get the coding environment that we want, with packages like git and sagemath, we need to use a virtual environment. This allows us to make a container for all the things we need that we can then activate, without installing them more widely in your home directory, or the network. Because this is quite a safe thing to do, even the QMUL conda environment allows it. 

To do this we will need to use the command line.

## Command line

In this course you should only need the command line to setup environments, navigate the directories and open the jupyter notebook, so you do not need to know the terminal commands in detail. 

If you are now asking yourself "what is a command line?" or "where do I find this thing called a terminal?", you will want to see the instructions  [[here|https://www.ionos.co.uk/help/email/troubleshooting-mail-basicmail-business/access-the-command-prompt-or-terminal]] and a list of the main commands [[here|https://www.codecademy.com/article/command-line-commands]]. Basically a command line is a more basic (but also more powerful) way of [telling the computer what to do](https://www.youtube.com/watch?v=QpWhugUmV5U).

**Note that the QMUL interface automatically opens a terminal when you click on the python3.8 button, but this is a windows prompt, and not a linux one. For this reason, many of the commands you find online will not work.**

For example, in linux, you use `ls` to list the files in the directory, whereas in windows it is `dir`. Google is going to be your friend here - for example, try googling "how to list directories in windows terminal".

I don't recommend getting too familiar with the windows commands since in any sensible software development environment you would use a linux terminal (including on Macs). 

## Set up the environments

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
conda create -n myenv python=3.9 scipy numpy math jupyter sage git
```

## Activate it

Activating environments is essential to making the software in the environments work well. Activation entails two primary functions: adding entries to PATH for the environment and running any activation scripts that the environment may contain. These activation scripts are how packages can set arbitrary environment variables that may be necessary for their operation. 

To activate your environment type:
```
conda activate myenv
```

## Remove the environment and start again

If all goes horribly wrong and you want to start again, you can simply remove the environment completely by typing:

```
conda remove --name myenv --all
```
and check it worked by doing 

```
conda info --envs
```
