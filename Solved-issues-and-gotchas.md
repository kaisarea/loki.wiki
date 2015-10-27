# Postgres not found, Anaconda, Python, ./shell
At one point I had a problem (October 26th, 2015) with the ./shell. The error message was this:
```python 
DEBUG: connect attempt 2, connection error:
Traceback (most recent call last):
 File "/home/econ/utility/web2py/gluon/dal.py", line 6475, in __init__
   self._adapter = ADAPTERS[self._dbname](*args)
 File "/home/econ/utility/web2py/gluon/dal.py", line 2255, in __init__
   raise RuntimeError, "%s is not available" % library
RuntimeError: postgres is not available
```

I was quite baffled by it. I tried changing some setting in `models/settings.py` and `models/__init__.py`. For a while I thought it was because I upgraded to a new postgresql v 9.4. But in the end I found that the system was a bit confused about python versions. I have been using anaconda for some data analysis on the Linode and for convenience I have included the path to anaconda in the `.bashrc` file definition of `PATH`. So the standard Python was in fact the Anaconda Python. And it seems this Python not surprisingly is not working well with the web2py system. So I edited the `/home/econ/loki/shell` file to include absolute path to Python and commented out the `PATH` definitions in `/home/econ/.bashrc`