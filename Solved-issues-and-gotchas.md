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

# Broken database tables (web2py and PostgreSQL)
There is a bit of a strange relationship between web2py and PostgreSQL. The data lives in postgres but at the same time the web2py seems to contain code that is capable of recreating the records in the database and the table schema. At some point as I was upgrading postgres from 9.2 to 9.4 to take advantage of some JSON functions I ran into some problems with some records existing already. The precise error message was the following:

```python
Fri Oct 23 22:52:07 2015
applications/utility/errors/171.64.70.185.2015-10-23.22-52-07.5fa8ab81-b1f6-4f33-baf0-f9d3af76444e
Traceback (most recent call last):
  File "/home/econ/utility/web2py/gluon/restricted.py", line 205, in restricted
    exec ccode in environment
  File "/home/econ/utility/web2py/applications/utility/models/__init__.py", line 287, in <module>
    define_database()
  File "/home/econ/utility/web2py/applications/utility/models/__init__.py", line 101, in define_database
    session.connect(request, response, db)  # store sessions in database
  File "/home/econ/utility/web2py/gluon/globals.py", line 523, in connect
    migrate=table_migrate,
  File "/home/econ/utility/web2py/gluon/dal.py", line 6851, in define_table
    polymodel=polymodel)
  File "/home/econ/utility/web2py/gluon/dal.py", line 804, in create_table
    self.create_sequence_and_triggers(query,table)
  File "/home/econ/utility/web2py/gluon/dal.py", line 2201, in create_sequence_and_triggers
    self.execute(query)
  File "/home/econ/utility/web2py/gluon/dal.py", line 1501, in execute
    return self.log_execute(*a, **b)
  File "/home/econ/utility/web2py/gluon/dal.py", line 1495, in log_execute
    ret = self.cursor.execute(*a, **b)
ProgrammingError: relation "web2py_session_utility" already exists
```
