# Install AlexCAD and dependencies

```
> pip install numpy
> pip install numpy-stl
> git clone git@github.com:wyolum/Alex.git
> cd Alex/scripts
> touch Alex_test.scad ## or wait for AlexCAD to generate this automatically
> openscad Alex_test.scad & ### background this task or launch OpenScad manually, file->open "Alex_test.scad"'
>                           ### in the OpenScad menu select Design->Automatically Reload and Preview
> python AlexCAD.py
```

![Congure SCAD](https://github.com/wyolum/Alex/blob/main/images/00_step.png?raw=true)
![New Part](https://github.com/wyolum/Alex/blob/main/images/01_step.png?raw=true)
![Rotate](https://github.com/wyolum/Alex/blob/main/images/02_step.png?raw=true)
3 Drag part in all four views.
![Align](https://github.com/wyolum/Alex/blob/main/images/04_step.png?raw=true)