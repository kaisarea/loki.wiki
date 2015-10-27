## Postgres not found, Anaconda, Python, ./shell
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

## Broken database tables (web2py and PostgreSQL)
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

For some reason this seemed to be affecting only the sandbox database (nail_utility and nail_utility_sandbox are separate databases). I have tried deleting the database but there was an error since web2py does not seem to contain the code to actually create the database:
```python
Sat Oct 24 18:55:18 2015
applications/utility/errors/73.225.78.86.2015-10-24.18-55-13.9d09de44-21a5-4441-8912-cc41df6e6854
Traceback (most recent call last):
  File "/home/econ/utility/web2py/gluon/restricted.py", line 205, in restricted
    exec ccode in environment
  File "/home/econ/utility/web2py/applications/utility/models/__init__.py", line 287, in <module>
    define_database()
  File "/home/econ/utility/web2py/applications/utility/models/__init__.py", line 100, in define_database
    db = SQLDB(database, pool_size=0) # try to experiment with the pool size!!!!!
  File "/home/econ/utility/web2py/gluon/dal.py", line 6494, in __init__
    raise RuntimeError, "Failure to connect, tried %d times:\n%s" % (attempts, tb)
RuntimeError: Failure to connect, tried 5 times:
Traceback (most recent call last):
  File "/home/econ/utility/web2py/gluon/dal.py", line 6475, in __init__
    self._adapter = ADAPTERS[self._dbname](*args)
  File "/home/econ/utility/web2py/gluon/dal.py", line 2260, in __init__
    self.pool_connection(connect)
  File "/home/econ/utility/web2py/gluon/dal.py", line 506, in pool_connection
    self.connection = f()
  File "/home/econ/utility/web2py/gluon/dal.py", line 2259, in connect
    return self.driver.connect(msg,**driver_args)
  File "/usr/lib/python2.7/dist-packages/psycopg2/__init__.py", line 179, in connect
    connection_factory=connection_factory, async=async)
OperationalError: FATAL:  database "nail_utility_sandbox" does not exist
```

So I created the database and restarted web2py. That alone was not enough. I had to turn on the migration in `/home/econ/loki/models/settings.py` and even then there was so much to rebuild that I was getting errors like these before things finally worked:

```python
Sat Oct 24 19:04:12 2015
applications/utility/errors/73.225.78.86.2015-10-24.19-04-12.b89938f1-063e-4f39-abab-01385e788795
Traceback (most recent call last):
  File "/home/econ/utility/web2py/gluon/restricted.py", line 205, in restricted
    exec ccode in environment
  File "/home/econ/utility/web2py/applications/utility/models/__init__.py", line 287, in <module>
    define_database()
  File "/home/econ/utility/web2py/applications/utility/models/__init__.py", line 125, in define_database
    db.Field('time_assigned', 'datetime'))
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
ProgrammingError: relation "conditions" does not exist
```

Only after refreshing the page a couple of times with migration on was everything (all the table schemas recreated) done. One thing to add is that it did not recreate the data which in the case of sandbox is not a big deal but would have to be taken into account when dealing with production data. In such a case using postgres backup tools would clearly be in order.
