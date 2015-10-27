I have installed anaconda on the Linode (/home/econ/anaconda). To run the notebook from the `econ` user I use 

```bash
/home/econ/anaconda/bin/ipython notebook --profile=nbserver
```

There is some configuration in `~/.ipython/`. Originally, I have set up this configuration for the `econ` user and I have so far failed to set it up properly for the `kaisar` user. At the moment when I try to run the notebook from the `kaisar` user it's opening the Lynx browser instead of letting me access it from another machine. I need to investigate how to correct this behavior.

This is the content of the `~/.ipython/` folder on the `econ` user:

```bash
econ@localhost:~/.ipython$ ls
extensions  ipython_notebook_config.py  nbextensions  profile_default  profile_nbserver  README
```

I attempted to copy over the folder to `/home/kaisar/.ipython/` and that successfully corrected the problem. The settings are in `~/.ipython/profile_nbserver/ipython_notebook_config.py`:

```python
c = get_config()
c.IPKernelApp.pylab = 'inline'  # if you want plotting support always
c.NotebookApp.certfile = u'/home/econ/mycert.pem'
c.NotebookApp.ip = '*' # this allows access from another machine
c.NotebookApp.open_browser = False # this avoids opening the browser; good for remote access
c.NotebookApp.password = u'sha1:c559328351f4:99f58ab7396c25f81e161a477ee0ac9a9ecf1ecf'
# It is a good idea to put it on a known, fixed port
c.NotebookApp.port = 9999
```

The notebook can then be accessed from `https://li420-32.members.linode.com:9999/notebooks/loki/data_extracts/Quality.ipynb`