_**With thanks to Dr Matthew Lewis and Prof. Thomas Prellberg at Queen Mary from whom these instructions have been borrowed. They are taken from the module [MTH5001 Introduction to Computer Programming](https://qmplus.qmul.ac.uk/course/view.php?id=20561), which is worth taking a look at if you are unfamiliar with python as there are more in depth discussion of the various basic functions, and many useful example notebooks.**_

The computer language chosen for this module is Python (http://www.python.org), more specifically Python 3. You should aim to work with Python version 3.8 or higher (and definitely not Python 2). The book A Beginner's Guide to Python 3 Programming by John Hunt is available for free at the library as an [ebook](https://search.library.qmul.ac.uk/iii/encore/record/C__Rb1674165__SA%20Beginner%27s%20Guide%20to%20Python%203%20Programming__Orightresult__U__X7?lang=eng&suite=def).

All the lab exercises are written as [Jupyter](http://jupyter.org) notebooks. A Jupyter notebook contains text boxes in [markdown](http://daringfireball.net/projects/markdown/) (the same format used for this wiki) and programme code in [Python](http://www.python.org), and the code can be run in the notebook rather than on the command line. They are especially useful for sharing code and results.

## Running Jupyter Notebook on Campus

The computer labs provide an installation of Jupyter Notebook with Python 3.9. This is ready to use, and here we will show you how to get started:

1. Load the shortcut called Python_3.9 (this can be found by searching for "Python" in the Start menu). A terminal window will open. 

2. Create a folder named MTH739 in the `G:\` drive, e.g. by typing the command `mkdir MTH739` at the terminal prompt.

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
