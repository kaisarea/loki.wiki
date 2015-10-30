This will detail my experiences from data extracts. I extract data in two steps. The first is usually a `SQL` query stored in a file, the second is some sort of `Python` post-processing. I set up an `anaconda` system to do data analysis.

## Image Tagging
For this extract I need the action `js log on user leaving` and `submits` because we determined that `finished` action could be the first time bonus `HIT` and we do not need that. Then we will need tags so we can compute the distance. I will need wages too. The earlier SQL and Python was a bit confusing. It was a very strange combination of Python and SQL in a sense that the SQL generated two data files, one for conditions and one for actions. The conditions included more than the conditions of that particular study so part of the Python code contained code to make another SQL query to filter away the redundant conditions. `https://li420-32.members.linode.com:9999/notebooks/loki/data_extracts/Quality.ipynb` is performing the data analysis. This file contains analysis on both prisoner and image tagging experiments. The analysis done requires a quality index, information about wages, information about conditions (including conditions on individual images), information about workerids so we can denote the cross-section units and information about time sequence for the time series dimension, assid and hitid are not strictly necessary because their meaning could be ambiguous.

### Latest Version of the Quality Extract
`/home/econ/loki/data_extracts/image_tagging_quality_panel.sql` is the latest version of the SQL query. First we collect and modify treatment conditions (need to be extracted from JSON entries in several steps for readability of the SQL query). In this most recent iteration I have come from being bearish on SQL a bit back to being bullish on it by returning some of the operations back to SQL code. For example, extraction of treatment conditions (agreeability) for specific images was returned to the SQL code using a full file name as a basis and applying regular expression and CASE expression on it to assign treatment/control dummies:

```SQL
    pictures AS (
    SELECT workerid, hitid, assid,
        CASE SUBSTRING((other::json->0)::text FROM '^"/static/genova/(treatment|control)/(?:[^/]+)"$')
            WHEN 'treatment' THEN 1
            WHEN 'control' THEN 0
        END AS Tpic1,
        CASE SUBSTRING((other::json->1)::text FROM '^"/static/genova/(treatment|control)/(?:[^/]+)"$')
            WHEN 'treatment' THEN 1
            WHEN 'control' THEN 0
        END AS Tpic2,
        CASE SUBSTRING((other::json->2)::text FROM '^"/static/genova/(treatment|control)/(?:[^/]+)"$')
            WHEN 'treatment' THEN 1
            WHEN 'control' THEN 0
        END AS Tpic3,
        CASE SUBSTRING((other::json->3)::text FROM '^"/static/genova/(treatment|control)/(?:[^/]+)"$')
            WHEN 'treatment' THEN 1
            WHEN 'control' THEN 0
        END AS Tpic4,
        CASE SUBSTRING((other::json->4)::text FROM '^"/static/genova/(treatment|control)/(?:[^/]+)"$')
            WHEN 'treatment' THEN 1
            WHEN 'control' THEN 0
        END AS Tpic5
    FROM actions
    WHERE study = 9 AND hitid IS NOT NULL AND assid IS NOT NULL AND workerid IS NOT NULL AND action = 'with pic'
    ),
```

#### Actions
In case of image tagging the following actions have `other` field that is not `NULL`:
```SQL
 accept
 finished
 with pic
 js log on user leaving
 display
 wait
```
This is unlike the prisoner where it seemed that the `submit` action was the one that contained the letter was the most reliable way of identifying actual submission (more reliable it seemed that the `finished` action that seemed to also have been triggered when worker sent the work but the work was not approved and the worker was not paid; for example because the letter was not the required length).

#### First HIT Summary

| Count        | Description           |
| -------------|:---------------------:|
| 4,467        | unique worker IDs     |
| 4,097        | `first time` actions unique on `workerid`, `hitid` and `workerid` |
| 3,753 | unique `finished` actions with empty `other` field |
| 3,884 | unique workers with `finished` action |
| 3,903 | unique workers with `first time` action |

#### How to identify the bonus first HITs? 
The basic question here is between `first time` actions and `finish` actions with empty `other` field.

There are 3,754 `finished` actions in study 9 that have `other` field empty. There are 43,618 `finished` actions in study 9 that have `other` field non-empty. Could the first time HIT be responsible for `finished` submissions with empty `other` field? There are 4,467 unique `workerid`s in study 9 that are not NULL so there are more unique workers than `finished` actions without `other` field. There are 3,884 unique workerids that finished a HIT. 3,903 is the number of unique workers who have the `first hit` action. 

I have been trying that again and there are 3,753 unique combinations of hitid, assid, workerid `finished` actions with NULL value in the `other` column. There are 4,097 unique combinations of hitid, assid, workerid `first time` actions. I also tried intersection of those two sets and it turns out that the set of `finished` actions with NULL value in the `other` column (with 3,753) is completely contained (subset) of the other set. So it looks like some workers had a `first time` action without a `finished` action. Now, the following SQL query summarizes the actions in those HITs:

```SQL
WITH difference AS (
    SELECT DISTINCT workerid, assid, hitid
    FROM actions
    WHERE study = 9 AND workerid IS NOT NULL AND hitid IS NOT NULL AND assid IS NOT NULL
        AND action = 'first time'
    EXCEPT
    SELECT DISTINCT workerid, assid, hitid
    FROM actions
    WHERE study = 9 AND action = 'finished' AND other IS NULL AND
        assid IS NOT NULL AND hitid IS NOT NULL AND workerid IS NOT NULL
)
SELECT a.action, COUNT(*)
FROM actions a
INNER JOIN difference d ON
    d.workerid = a.workerid AND
    d.assid = a.assid AND
    d.hitid = a.hitid
GROUP BY a.action
```

The result is:
```SQL
   action   | count 
------------+-------
 accept     |   344
 first time |   436
 wait       |   345
 with pic   |    91
 display    |   436
(5 rows)
```

We do not see any `finish` actions! Looks like `finish` action does not always have to accompany a `first time` action. What is interesting about these guys, however, is also that these guys apparently did not submit any work. Very few workers from this group are workers who worked in another study of ours. Why should I be interested in these guys? They never submit and they have only 91 `with pic` actions so that means they rarely get to actually see the pictures (and the conditions accordingly). However, they do seem to have a lot of `display` actions. 


```SQL
       workerid        |             hitid              |             assid              |         action         |        time         
-----------------------+--------------------------------+--------------------------------+------------------------+---------------------
 A0017268R9SKD8U2Y3F   | 3VZYA8PITOYQEJWTV2TKUQXOL4T50S | 3CFVK00FWLL2G3JNFGUA80YX98S6LG | accept                 | 2014-11-20 02:23:10
 A0017268R9SKD8U2Y3F   | 3VZYA8PITOYQEJWTV2TKUQXOL4T50S | 3CFVK00FWLL2G3JNFGUA80YX98S6LG | display                | 2014-11-20 02:23:10
 A0017268R9SKD8U2Y3F   | 3VZYA8PITOYQEJWTV2TKUQXOL4T50S | 3CFVK00FWLL2G3JNFGUA80YX98S6LG | first time             | 2014-11-20 02:23:10
 A0017268R9SKD8U2Y3F   | 3VZYA8PITOYQEJWTV2TKUQXOL4T50S | 3CFVK00FWLL2G3JNFGUA80YX98S6LG | with pic               | 2014-11-20 02:23:10
 A0017268R9SKD8U2Y3F   | 3VZYA8PITOYQEJWTV2TKUQXOL4T50S | 3CFVK00FWLL2G3JNFGUA80YX98S6LG | display                | 2014-11-20 02:23:23
 A0017268R9SKD8U2Y3F   | 3VZYA8PITOYQEJWTV2TKUQXOL4T50S | 3CFVK00FWLL2G3JNFGUA80YX98S6LG | first time             | 2014-11-20 02:23:23
 A0017268R9SKD8U2Y3F   | 3VZYA8PITOYQEJWTV2TKUQXOL4T50S | 3CFVK00FWLL2G3JNFGUA80YX98S6LG | finished               | 2014-11-20 02:23:23
 A0017268R9SKD8U2Y3F   | 3BC9H1KCYUCHOX7YZBR2CI4LHE6YWX | 34S6N1K2ZVJIDS34BZLE5RNNIM7LHV | accept                 | 2014-11-20 02:23:30
 A0017268R9SKD8U2Y3F   | 3BC9H1KCYUCHOX7YZBR2CI4LHE6YWX | 34S6N1K2ZVJIDS34BZLE5RNNIM7LHV | display                | 2014-11-20 02:23:30
 A0017268R9SKD8U2Y3F   | 3BC9H1KCYUCHOX7YZBR2CI4LHE6YWX | 34S6N1K2ZVJIDS34BZLE5RNNIM7LHV | with pic               | 2014-11-20 02:23:30
 A0017268R9SKD8U2Y3F   | 33TGB4G0LPH0WBDUZA0P6KQDBEVTXX | 3TYCR1GOTCJ44D3YHLRL5YRSECOZLZ | accept                 | 2014-11-20 02:30:03
 A0017268R9SKD8U2Y3F   | 33TGB4G0LPH0WBDUZA0P6KQDBEVTXX | 3TYCR1GOTCJ44D3YHLRL5YRSECOZLZ | display                | 2014-11-20 02:30:03
 A0017268R9SKD8U2Y3F   | 33TGB4G0LPH0WBDUZA0P6KQDBEVTXX | 3TYCR1GOTCJ44D3YHLRL5YRSECOZLZ | with pic               | 2014-11-20 02:30:03
 A0017268R9SKD8U2Y3F   | 3J6BHNX0U9SWHY933VZO7RCJQNFNKM | 3W2LOLRXLBFKIGZPM4L74VCEGXVRKU | display                | 2014-11-20 17:56:35
 A0017268R9SKD8U2Y3F   | 3J6BHNX0U9SWHY933VZO7RCJQNFNKM | 3W2LOLRXLBFKIGZPM4L74VCEGXVRKU | accept                 | 2014-11-20 17:56:35
 A0017268R9SKD8U2Y3F   | 3J6BHNX0U9SWHY933VZO7RCJQNFNKM | 3W2LOLRXLBFKIGZPM4L74VCEGXVRKU | with pic               | 2014-11-20 17:56:35
 A0017268R9SKD8U2Y3F   | 3G57RS03HH5XATZ7APXYDEQ3I5F52K | 3BWI6RSP7G97EXN0H4CY1J89VWL7EN | display                | 2014-11-23 02:36:43
 A0017268R9SKD8U2Y3F   | 3G57RS03HH5XATZ7APXYDEQ3I5F52K | 3BWI6RSP7G97EXN0H4CY1J89VWL7EN | with pic               | 2014-11-23 02:36:43
 A0017268R9SKD8U2Y3F   | 3G57RS03HH5XATZ7APXYDEQ3I5F52K | 3BWI6RSP7G97EXN0H4CY1J89VWL7EN | accept                 | 2014-11-23 02:36:43
 A0017268R9SKD8U2Y3F   | 3ZVPAMTJWN3CUA5C6BVQIJP0K7EGRZ | 3SKEMFQBZ35E0BKTNVF7DEH9QH98KP | accept                 | 2014-11-24 04:43:43
 A0017268R9SKD8U2Y3F   | 3ZVPAMTJWN3CUA5C6BVQIJP0K7EGRZ | 3SKEMFQBZ35E0BKTNVF7DEH9QH98KP | display                | 2014-11-24 04:43:43
 A0017268R9SKD8U2Y3F   | 3ZVPAMTJWN3CUA5C6BVQIJP0K7EGRZ | 3SKEMFQBZ35E0BKTNVF7DEH9QH98KP | with pic               | 2014-11-24 04:43:43
 A0017268R9SKD8U2Y3F   |                                 
```

The above records from the study 9 illustrate some issues with the data. For example, we look up the `first hit` action and notice that under the same `HIT` ID and assignment ID we find the `with pic` action which is associated with worker seeing images (and the actual task). The same HIT/assignment ID pair has also the `finished` action. This worker then goes on to see another assignment (new ID) and views the images (the `with pic` action) but does not submit (no `finished` action). This worker then comes back 7 minutes later to receive a new assignment (new ID) and yet again does not log any `finished` action. This is then repeated several times without a `finished` action. The question is: how many HITs did the worker submit excluding the first time HIT? 0 or 1?

If we examine the content of the other field:

```SQL
       workerid        |             hitid              |             assid              |         action         |        time         | other_content 
-----------------------+--------------------------------+--------------------------------+------------------------+---------------------+---------------
 A0017268R9SKD8U2Y3F   | 3VZYA8PITOYQEJWTV2TKUQXOL4T50S | 3CFVK00FWLL2G3JNFGUA80YX98S6LG | accept                 | 2014-11-20 02:23:10 | present
 A0017268R9SKD8U2Y3F   | 3VZYA8PITOYQEJWTV2TKUQXOL4T50S | 3CFVK00FWLL2G3JNFGUA80YX98S6LG | display                | 2014-11-20 02:23:10 | present
 A0017268R9SKD8U2Y3F   | 3VZYA8PITOYQEJWTV2TKUQXOL4T50S | 3CFVK00FWLL2G3JNFGUA80YX98S6LG | first time             | 2014-11-20 02:23:10 | null
 A0017268R9SKD8U2Y3F   | 3VZYA8PITOYQEJWTV2TKUQXOL4T50S | 3CFVK00FWLL2G3JNFGUA80YX98S6LG | with pic               | 2014-11-20 02:23:10 | present
 A0017268R9SKD8U2Y3F   | 3VZYA8PITOYQEJWTV2TKUQXOL4T50S | 3CFVK00FWLL2G3JNFGUA80YX98S6LG | display                | 2014-11-20 02:23:23 | present
 A0017268R9SKD8U2Y3F   | 3VZYA8PITOYQEJWTV2TKUQXOL4T50S | 3CFVK00FWLL2G3JNFGUA80YX98S6LG | first time             | 2014-11-20 02:23:23 | null
 A0017268R9SKD8U2Y3F   | 3VZYA8PITOYQEJWTV2TKUQXOL4T50S | 3CFVK00FWLL2G3JNFGUA80YX98S6LG | finished               | 2014-11-20 02:23:23 | null
 A0017268R9SKD8U2Y3F   | 3BC9H1KCYUCHOX7YZBR2CI4LHE6YWX | 34S6N1K2ZVJIDS34BZLE5RNNIM7LHV | accept                 | 2014-11-20 02:23:30 | present
 A0017268R9SKD8U2Y3F   | 3BC9H1KCYUCHOX7YZBR2CI4LHE6YWX | 34S6N1K2ZVJIDS34BZLE5RNNIM7LHV | display                | 2014-11-20 02:23:30 | present
 A0017268R9SKD8U2Y3F   | 3BC9H1KCYUCHOX7YZBR2CI4LHE6YWX | 34S6N1K2ZVJIDS34BZLE5RNNIM7LHV | with pic               | 2014-11-20 02:23:30 | present
 A0017268R9SKD8U2Y3F   | 33TGB4G0LPH0WBDUZA0P6KQDBEVTXX | 3TYCR1GOTCJ44D3YHLRL5YRSECOZLZ | accept                 | 2014-11-20 02:30:03 | present
 A0017268R9SKD8U2Y3F   | 33TGB4G0LPH0WBDUZA0P6KQDBEVTXX | 3TYCR1GOTCJ44D3YHLRL5YRSECOZLZ | display                | 2014-11-20 02:30:03 | present
 A0017268R9SKD8U2Y3F   | 33TGB4G0LPH0WBDUZA0P6KQDBEVTXX | 3TYCR1GOTCJ44D3YHLRL5YRSECOZLZ | with pic               | 2014-11-20 02:30:03 | present
 A0017268R9SKD8U2Y3F   | 3J6BHNX0U9SWHY933VZO7RCJQNFNKM | 3W2LOLRXLBFKIGZPM4L74VCEGXVRKU | with pic               | 2014-11-20 17:56:35 | present
 A0017268R9SKD8U2Y3F   | 3J6BHNX0U9SWHY933VZO7RCJQNFNKM | 3W2LOLRXLBFKIGZPM4L74VCEGXVRKU | accept                 | 2014-11-20 17:56:35 | present
 A0017268R9SKD8U2Y3F   | 3J6BHNX0U9SWHY933VZO7RCJQNFNKM | 3W2LOLRXLBFKIGZPM4L74VCEGXVRKU | display                | 2014-11-20 17:56:35 | present
 A0017268R9SKD8U2Y3F   | 3G57RS03HH5XATZ7APXYDEQ3I5F52K | 3BWI6RSP7G97EXN0H4CY1J89VWL7EN | display                | 2014-11-23 02:36:43 | present
 A0017268R9SKD8U2Y3F   | 3G57RS03HH5XATZ7APXYDEQ3I5F52K | 3BWI6RSP7G97EXN0H4CY1J89VWL7EN | with pic               | 2014-11-23 02:36:43 | present
 A0017268R9SKD8U2Y3F   | 3G57RS03HH5XATZ7APXYDEQ3I5F52K | 3BWI6RSP7G97EXN0H4CY1J89VWL7EN | accept                 | 2014-11-23 02:36:43 | present
 A0017268R9SKD8U2Y3F   | 3ZVPAMTJWN3CUA5C6BVQIJP0K7EGRZ | 3SKEMFQBZ35E0BKTNVF7DEH9QH98KP | accept                 | 2014-11-24 04:43:43 | present
 A0017268R9SKD8U2Y3F   | 3ZVPAMTJWN3CUA5C6BVQIJP0K7EGRZ | 3SKEMFQBZ35E0BKTNVF7DEH9QH98KP | display                | 2014-11-24 04:43:43 | present
 A0017268R9SKD8U2Y3F   | 3ZVPAMTJWN3CUA5C6BVQIJP0K7EGRZ | 3SKEMFQBZ35E0BKTNVF7DEH9QH98KP | with pic               | 2014-11-24 04:43:43 | present
```

we find that the only `finished` action in this set for this worker had empty `other` field. This makes us more likely to believe that this `finished` action in fact merely referred to the `first time` HIT. So, in conclusion, we are lead to belive that this worker had one `finished` action, two `first time` actions and no submit. The HIT ID on the first `finished` action was the same as the HIT ID on the `first time` action. What we also notice is that this individual does not have any `js log on user leaving` action despite the fact that this worker has seen the HIT without submitting. This intuition is confirmed by looking at data from another worker. This suggests the following strategy for the data extract. I can take all the HITs that have a finished action that has a non-NULL content in the `other` field. That way I can avoid having to do a difference between two sets (all HITs minus `first time` HITs which is what I did for the prisoner quality extract). 

In the earlier data extract file `/home/econ/loki/data_extracts/quality_data_image_tagging.py` the parsing of the JSON data in the other `column` for image tags was done in Python. I will now transfer this functionality back into the SQL query. `work_limit` in conditions table in the JSON `other` column in study 9 is always 50, there is no variation so I will drop it from the SQL query. Another puzzling aspect that was showing up in the prisoner data is the ability of some workers to skip over HITs without submitting and then viewing another one.

It appears as if the workers in the experiment were in fact able to wait out a HIT with conditions they did not like (maybe on a different day as different phases had different conditions) as the following data shows:

```SQL
       workerid        | time_period | disagreeable |    image_tag_1     
-----------------------+-------------+--------------+--------------------
 A0017268R9SKD8U2Y3F   |           1 |           20 | 
 A0017268R9SKD8U2Y3F   |           2 |           20 | 
 A0017268R9SKD8U2Y3F   |           3 |           60 | 
 A0017268R9SKD8U2Y3F   |           4 |            0 | 
 A0017268R9SKD8U2Y3F   |           5 |           80 | 
 A00191882MY7HMU9HDWM2 |           1 |            0 | "bike"
 A00191882MY7HMU9HDWM2 |           2 |            0 | "hair"
 A00191882MY7HMU9HDWM2 |           3 |            0 | "hungry"
 A00191882MY7HMU9HDWM2 |           4 |           60 | 
 A014297063OPPUEBTOLM  |           1 |            0 | "dessert"
 A014570429HSF84C0QZCF |           1 |           20 | 
 A014570429HSF84C0QZCF |           2 |           20 | 
 A014570429HSF84C0QZCF |           3 |           60 | 
 A07470353L7983ZPFPYV2 |           1 |           20 | 
 A0784745QMLL9WSFGA6H  |           1 |           40 | "flowers"
 A0784745QMLL9WSFGA6H  |           2 |           40 | 
 A082691436IDCD0I07Z7X |           1 |           80 | 
 A10075453GKWMB0SRB9SQ |           1 |           40 | 
```

#### Total Number of Observations
I am still having problems with too many observations. The latest data extract I put together outputs 58,836 observations. When I counted all the unique combinations of workerid, assid, and hitid, however, the result is 100,404. This number falls to 61,925, however, as soon as we discard observations with `NULL` values for `workerid`. This number falls further to 59,703 when the same precaution is taken to the `assid` and `hitid` fields. This number falls further to 55,606 after `first time` HITs are removed. 
Does this suggest there are only around 4,000 first time HITs? Indeed, another query shows there are 4,097 `first time` HITs. This would make sense if the `first time` action means the submission rather than the initiation of the `first time` HIT. This would also make sense given that we know their workerid at that point. This number should then be fairly close to the number of unique workerids in the dataset. A query for a number of unique workerids gives 4,467. This could mean that there are 370 workers who did not have to do first time bonus HIT because they have done one of our experiments before. Indeed an `INTERSECT` query says 586 workers from study 9 are recorded in the database in another study. I could also try to see whether these guys have logged a `first time` action. Looks like 26 of these 586 workers have indeed done the `first time` HIT. Maybe it's not really about whether we have them in our database but about whether Amazon remembers them working for our requester ID. The total number of workers that ever worked on any HIT is 7,071. For the purposes of this extract I have ruled out all the first time HITs so a figure around half of that number would make sense for the size of the dataset.

```SQL
SELECT COUNT(*) FROM
(
    SELECT DISTINCT workerid, hitid, assid FROM actions WHERE study = 9
    EXCEPT
    SELECT DISTINCT workerid, hitid, assid FROM actions WHERE study = 9 AND action = 'first time'
) drop_first_time_hits
;
```

The above query generates 96,307 observations. When we modify the query in the first part to take only finished HITs, however, the result changes to 43,618 (see below for the modified query).

```SQL
SELECT COUNT(*) FROM
(
    SELECT DISTINCT workerid, hitid, assid FROM actions WHERE study = 9 AND action = 'finished'
    EXCEPT
    SELECT DISTINCT workerid, hitid, assid FROM actions WHERE study = 9 AND action = 'first time'
) drop_first_time_hits
;
```

When the query is further modified to exclude `NULL` observations for the `workerid`, `hitid`, `assid` fields the results remain unchanged. So why does the diagnostic query generate fewer observations than the complete query? When I count the number of observations in the `ranked_hits` subquery I created the number is 55,606. Surprisingly enough, the `all_hits` subquery contains only 59,703. This is the one that is supposed to contain `first time` HITs as well.

The following query shows all the actions in the study 9 and how many workers logged them:
```SQL
nail_utility=> select action, count(distinct workerid) from actions where study = 9 group by action;
         action         | count 
------------------------+-------
 accept                 |  4462
 display                |  4462
 finished               |  3884
 first time             |  3903
 js log on user leaving |     8
 preview                |     0
 survey                 |  2222
 wait                   |   533
 with pic               |  4338
 work quota reached     |   240
```

## Prisoner
There are 8 different actions in study 5 (prisoner). The most common action is `display`. 
When does this action get triggered? I should get into the code and investigate. 
The `submit` action is the least common and `finished` has different frequency than 
`submit` leading to the question of what is the difference between them and which 
one actually signals that the user has in fact sent us the work. `submit` is an action 
that is triggered from the controller while `finished` does not seem to be triggered 
from there. The prisoner model code seems to no longer exist in the
Linode. The `utiliscope` code seems to use the `finished` action when it tries to 
evaluate whether to award bonus to workers. `log_action()` and `record_action()` are the same 
functions and `finished` is logged from the `__init__.py`, specifically from the `hit_finished()` function. So it looks like in the case of the prisoner submit means that user has clicked `Send` but
apparently some check is evaluated on the server side (length of the letter) and if this
check fails `finished` action is recorded. This does not, however, explain why there are
more finished actions than submit actions. If anything, given what I saw in the code,
it should be the other way around. Maybe I can figure something out by making a more
diagnostic query. I could look at how many unique hitids are associated with every action.
Interestingly enough, all numbers go down. The accept and display actions have the same
frequency. Submit actions are still the ones with lowest frequency but finished is no longer
second behind, it's in fact the third most common action. I am leaning towards taking the
submit action as a source of data for work done. Since this is finally not the time when
I am always sloppy I should construct a query that would help me figure out whether there
are any unique `workerid`, `assid`, `hitid` combinations with more than one submits. So it looks
like there is 48 combinations of `workerid`, `hitid`, `assid` that have more than one submit.
Looks like there really was a server-side mechanism for rejecting letters and this
apparently made some people to re-write the letters so in 48 case people re-submitted the
letters, sometimes more than once. In which case I should probably take the last letter
but also check whether the last submission was actually paid. The problem is we do not
actually have records of payments so we don't know who got paid and who did not.
We can take `with prisoner` action as an instance in which people have seen assignment.
I am also under the impression that `finished` can be used for first time hit but submit
cannot which would make it an effective way of distinguishing the two. More and more
I become convinced that the first hit does not include the `with prisoner` action
and does include the `finished` action while the latter HITs include `submit` action
along with `finished` action.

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