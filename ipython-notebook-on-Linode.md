I have installed anaconda on the Linode (/home/econ/anaconda). To run the notebook from the `econ` user I use 

```bash
/home/econ/anaconda/bin/ipython notebook --profile=nbserver
```

There is some configuration in `~/.ipython/`. Originally, I have set up this configuration for the `econ` user and I have so far failed to set it up properly for the `kaisar` user. At the moment when I try to run the notebook from the `kaisar` user it's opening the Lynx browser instead of letting me access it from another machine. I need to investigate how to correct this behavior.

```bash
econ@localhost:~/.ipython$ ls
extensions  ipython_notebook_config.py  nbextensions  profile_default  profile_nbserver  README
```