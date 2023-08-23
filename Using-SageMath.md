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