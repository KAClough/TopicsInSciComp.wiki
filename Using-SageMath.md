## Using SageMath if you have Windows or are using the Campus machines

We will use [CoCalc](https://cocalc.com) to run SageMath notebooks where needed. You should set up a (free) profile there so that you can save things in your profile.

Set up a project (if you get stuck, ChatGPT is built in to help you!), and a SageMath notebook (similar to a Jupyter notebook, but with more functionality).

In the prompt type
```
u = var('u')
diff(sin(u), u)
```
And shift-enter to execute. This should return `cos(u)`, showing that it is working correctly.

<img width="1285" alt="image" src="https://github.com/KAClough/TopicsInSciComp/assets/22890069/a9cca8a1-8aa7-41a4-bb31-c3c7a184b6ff">

## Using SageMath if you have installed Anaconda on your linux/Mac/WSL machine

You should have previously added conda-forge using:
```
conda config --add channels conda-forge
```
Now install sage by doing:
```
conda install sage
```
You can either do this in your virtual environment, or just do a general install on your machine if you think SageMath will be something you use frequently. Further details can be found [here](https://doc.sagemath.org/html/en/installation/conda.html), but you should not need them.

Once installed, try to open a sagemath jupyter notebook using the terminal command
```
sage -jupyter notebook
```
Create a new SageMath notebook (click on `New` in the top right of the jupyter notebook interface, and select a SageMath notebook). In the prompt type
```
u = var('u')
diff(sin(u), u)
```
And shift-enter to execute. This should return `cos(u)`, showing that it is working correctly.