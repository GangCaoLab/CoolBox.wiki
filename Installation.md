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

Or, you can choice to use docker on Windows.

## Docker

Pull the CoolBox docker image:

```
$ docker pull nanguage/coolbox
```

Run a container, with mount current directory in file system to the '/data' in the container.
And binding the container port 8888(jupyter default port) to the host port 9000:

```
$ docker run -ti -p 9000:8888 nanguage/coolbox:latest
```

Then run jupyter notebook in the container:

```
$ jupyter notebook --ip=0.0.0.0 --allow-root
```
