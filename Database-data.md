This will detail my experiences from data extracts. I extract data in two steps. The first is usually a `SQL` query stored in a file, the second is some sort of `Python` post-processing. I set up an `anaconda` system to do data analysis.

## Image Tagging

## Prisoner
`yuno.us:/home/econ/loki/data_extracts/prisoner_sentiment.py` contains the post-processing Python code.

Looks like sometimes a `HIT` that is flagged as `HIT` number 5, by my earlier attempt
to rank HITs in order they are worked on by the worker, still show up as
`submit_first_hit`. Then there is I guess the age old issue where HIT ID and assignment
ID are not in one-to-one mapping.

What is the difference between accept action on the first HIT and between 
`utiliscope/submit_first_hit`? Because it looks like sometimes the former shows up 
without the latter. How does this relate to the `workerid` first time appearing 
in our database? Because that does seem to happen right after they click through 
the first time bonus.

I would just look at the actions that actually have a workerid on them because the rest
of them are preview actions and that's before the worker clicks through and we
do not know at that point who they are unless they continue through the button.
So first step is to get rid of the stuff where assid is NULL. Then we can order
them by time and drop redundant observations. Then we need a list of submits
and then we simply look at all observations minus the submits to get the views.
All this has to be done on the level of assignment IDs rather than HIT IDs because
workers cannot work on both of them at the same time.


I have concluded that there is no perfect way how to perform the extract as none of the indicators
in the database are perfectly reliable. The assignment IDs, the HIT IDs, the actions logged
in the database, they are all flawed to some extent. While I have not performed a precise
evaluation of which measure is flawed more, I will for the time being use the actions --
with prisoner and submit to perform the data extract. Another interesting aspect is the ability
of the workers to wait out a specific HIT. It seems that they can leave a HIT and come
back and get a different HIT which I previously thought was impossible. So they can
accumulated a couple of non-submits in a row. Looks like the data extract is present
in .csv format on the Linode.
