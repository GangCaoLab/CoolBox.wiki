## Requirement
### Python version requirement

Only supprt Python version >= 3.4

### Python package requirement
#### Install Jupyter and ipywidgets. 
Because CoolBox GUI widgets is implement with ipywidgets, you should install and enable it.

```
$ pip install jupyter
$ pip install ipywidgets
$ jupyter nbextension enable --py widgetsnbextension
```

## Install with pip

```
$ pip install coolbox
```

## For Windows Users

Because there are no suitable package for read bigWig file under Windows
environment, CoolBox not support run on Windows natively for now.
But you can use the WSL(Windows Subsystem for Linux) to run it.
See [this](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
