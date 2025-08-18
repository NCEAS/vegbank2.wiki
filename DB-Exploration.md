# Empty tables

- commlineage
- plantlineage
- partymember
- referencealtident
- note

# Community Concepts (cc: commconcept)

## NVC community concepts

In the original VegBank system, it appears NVC "Standard" concepts are those associated with a currently accepted comm status record that links to party `VB.Py.512.NATURESERVE`. For example, see:
- [Here](https://github.com/NCEAS/vegbank/blob/master/src/sql/periodic_cron_sql.sql#L42) for a query that counts the number of NVC community concepts in VegBank, using this party. This statistic is reported on the original homepage.
- [Here](https://github.com/NCEAS/vegbank/blob/master/src/sql/create_vegbank_views.sql#L254) for definition of standard commname views, again limited to this party.

Consider the following:
```sql
SELECT cu.commname AS code,
       LEFT(cc.commname, 50) || '...' AS name,
       cc.d_obscount
  FROM commconcept cc
  JOIN commstatus cs USING (commconcept_id)
  JOIN party py USING (party_id)
  JOIN commusage cu USING (commconcept_id)
  WHERE cu.classsystem = 'Code'
    AND LOWER(py.accessioncode) = 'vb.py.512.natureserve'
    AND cs.commconceptstatus='accepted'
    AND cs.stopdate is null
  ORDER BY cc.d_obscount DESC
  LIMIT 20;
/*
    code    |                         name                          | d_obscount
------------+-------------------------------------------------------+------------
 CEGL006271 | Quercus (montana, coccinea) / Kalmia latifolia / (... |        362
 CEGL007543 | Liriodendron tulipifera - Betula lenta - Tsuga can... |        348
 CEGL007267 | Quercus montana - (Quercus rubra) - Carya spp. / O... |        324
 CEGL007230 | Quercus alba - Quercus (rubra, montana) / Rhododen... |        294
 CEGL008475 | Quercus alba - Quercus rubra - Carya tomentosa / V... |        289
 CEGL007710 | Liriodendron tulipifera - Fraxinus americana - (Ae... |        250
 CEGL007097 | Pinus pungens - Pinus rigida - (Quercus montana) /... |        204
 CEGL006075 | Fagus grandifolia - Quercus (alba, rubra) - Liriod... |        195
 CEGL007692 | Quercus alba - Quercus rubra - Quercus montana / C... |        187
 CEGL007695 | Aesculus flava - Acer saccharum - (Tilia americana... |        186
 CEGL005222 | Liriodendron tulipifera - Tilia americana var. het... |        185
 CEGL006299 | Quercus montana - (Quercus coccinea, Quercus rubra... |        184
 CEGL002445 | Pinus strobus / Acer spicatum - Corylus cornuta Fo... |        178
 CEGL004996 | Pinus (pungens, rigida) - Quercus montana / (Querc... |        169
 CEGL007300 | Quercus rubra / (Vaccinium simulatum, Rhododendron... |        150
 CEGL006286 | Quercus montana - Quercus rubra / Rhododendron max... |        137
 CEGL002446 | Picea glauca - Abies balsamea / Acer spicatum / Ru... |        127
 CEGL006282 | Quercus montana - Quercus (rubra, velutina) / Vacc... |        126
 CEGL006057 | Quercus montana - Quercus rubra / Hamamelis virgin... |        125
 CEGL008645 | Quercus douglasii / Bromus sp. - Daucus pusillus W... |        125
*/
```

As of the VegBank transition, there are:
- 10,695 of these so-called standard NVC concepts
  - 1,703 have at least one associated plot observation
  - Of these, 1,680 are Associations (based on having a CEGL code) and 23 are Alliances (based on having A codes) ... though note that 54 of the CEGL code records are missing `commStatus.commLevel` (the rest have 'Alliance' or 'Association' comm levels, as expected)
- An additional 22,835 comm concept records are accepted but have a non-null stop date
- An additional 1,819 comm concept records have no stop date but are not accepted
- An additional 348 comm concept records are not accepted and have a non-null stop date
- Hence a total of 35,697 comm concept records are associated with party `VB.Py.512.NATURESERVE`, included both records that are current/accepted and those that are not

With that in mind, consider the following breakdown:

```sql
SELECT LOWER(py.accessioncode) = 'vb.py.512.natureserve' AS is_natureserve,
       LOWER(cs.commconceptstatus) as status,
       cs.stopdate IS NOT NULL as has_stopped,
       COUNT(*) AS n_records,
       COUNT(DISTINCT cc.commconcept_id) AS n_comm_concepts
  FROM commconcept cc
  LEFT JOIN commstatus cs USING (commconcept_id)
  LEFT JOIN party py USING (party_id)
  GROUP BY LOWER(py.accessioncode) = 'vb.py.512.natureserve',
           LOWER(cs.commconceptstatus),
           cs.stopdate IS NOT NULL
  ORDER BY is_natureserve DESC,
           LOWER(cs.commconceptstatus),
           cs.stopdate IS NOT NULL;
/*
 is_natureserve |    status    | has_stopped | n_records | n_comm_concepts
----------------+--------------+-------------+-----------+-----------------
                |              | f           |        33 |              33
 t              | accepted     | f           |     10695 |           10695 -- Current accepted NVC
 t              | accepted     | t           |     22833 |           22833 -- Obsolete accepted NVC?
 t              | not accepted | f           |       361 |             361 -- Current not accepted NVC
 t              | not accepted | t           |         4 |               4 -- Obsolete not accepted NVC?
 t              | provisional  | f           |      1458 |            1458 -- Current provisional NVC
 t              | provisional  | t           |       344 |             344 -- Obsolete provisional NVC?
 f              | accepted     | f           |      2213 |            2100 -- Current undetermined non-NVC **note duplicates**
 f              | undetermined | f           |      1133 |            1133 -- Current undetermined non-NVC
*/
```

## Non-NVC concepts (apparently)

Of the 38,961 total community concepts, 35,695 are associated with NVC per the party designation above, leaving 3,266 remaining concepts.
```sql
SELECT py.accessioncode = 'VB.Py.512.NATURESERVE' AS is_nvc,
       COUNT(DISTINCT commconcept_id) AS n_cc_ids,
       COUNT(*) AS n_records
  FROM commconcept cc
  LEFT JOIN commstatus cs USING (commconcept_id)
  LEFT JOIN party py USING (party_id)
  GROUP BY py.accessioncode = 'VB.Py.512.NATURESERVE'
  ORDER BY n_cc_ids desc;
/*
 is_nvc | n_cc_ids | n_records
--------+----------+-----------
 t      |    35695 |     35695
 f      |     3233 |      3346
        |       33 |        33
*/
```

These associated comm status records collectively come from ~12 contributing parties.
```sql
SELECT py.givenname,
       py.surname,
       COUNT(DISTINCT commconcept_id),
       COUNT(*)
  FROM commconcept cc
  LEFT JOIN commstatus cs USING (commconcept_id)
  LEFT JOIN party py USING (party_id)
  WHERE py.accessioncode IS NULL
     OR py.accessioncode <> 'VB.Py.512.NATURESERVE'
  GROUP BY py.givenname,
           py.surname
  ORDER BY COUNT(DISTINCT commconcept_id) DESC;
-- results not shown here
```

## Misc

Note there are 56 comm concepts (all of which are non-NVC concepts) with more than one comm status record; in all cases the comm concept status is 'accepted' with no stopdate, so these appear to be unintentional duplicates.
```sql
SELECT cc.commconcept_id,
       COUNT(*) n_status_records
  FROM commconcept cc
  JOIN commstatus cs USING (commconcept_id)
  GROUP BY commconcept_id
  HAVING 1 < count(*);
```

On a related note, 83 comm concepts (this time included 2 NVC concepts, but of which are accepted but obsolete) have multiple commusage records for class system "Code" -- and in all cases, the codes themselves (i.e., commname values) are identical across the repeated records.
```sql
SELECT cc.commconcept_id,
       COUNT(*) n_usage_code_records,
       COUNT(DISTINCT cu.commname) n_distinct_codes
  FROM commconcept cc
  JOIN commusage cu USING (commconcept_id)
  WHERE LOWER(cu.classsystem) = 'code'
  GROUP BY commconcept_id
  HAVING 1 < count(*);
```

# Community Classifications

### (1) How many classifications per observation?

Of our ~115K plot observations, nearly 20K do not have a community classification. Of the ~95K plot observations that _do_ have a community classification, 95% have exactly one, but another 4K have two classifications, and the remaining several hundred have between 3-10 classifications.

```sql
SELECT n_classifications,
       COUNT(*)
  FROM (
     SELECT observation_id,
            COUNT(cl.observation_id) AS n_classifications
       FROM observation
       LEFT JOIN commclass cl USING (observation_id)
       GROUP BY observation_id)
  GROUP BY n_classifications
  ORDER BY n_classifications;
/*
 n_classifications | count
-------------------+-------
                 0 | 19933
                 1 | 91011
                 2 |  3955
                 3 |   301
                 4 |    99
                 5 |    43
                 6 |   132
                 7 |    11
                 8 |   134
                 9 |     1
                10 |     4
*/
```

### (2) How many interpretations per classification?

Of our ~102K comm classifications, all but 350 have a community interpretation. These almost all have exactly one interpretation, but ~600 have 2-5 interpretations.

```sql
SELECT n_interpretations,
       COUNT(*)
  FROM (
     SELECT commclass_id,
            COUNT(ci.commclass_id) AS n_interpretations
       FROM commclass
       LEFT JOIN comminterpretation ci USING (commclass_id)
       GROUP BY commclass_id)
  GROUP BY n_interpretations
  ORDER BY n_interpretations;
/*
 n_interpretations | count
-------------------+--------
                 0 |    352
                 1 | 101477
                 2 |    445
                 3 |     85
                 4 |      1
                 5 |     65
*/
```

### (3) Do all of these interpretations link to a community concept?

Almost ... but not quite!
```sql
SELECT commconcept_id IS NOT NULL AS has_comm_concept,
       COUNT(*)
   FROM comminterpretation
   GROUP BY commconcept_id IS NOT NULL;
/*
 has_comm_concept | count
------------------+--------
 f                |     63
 t                | 102888
*/
```

# Projects (pj: project)

```sql
select count(*),
       count(projectname) as n_name,
       count(distinct projectname) as n_distinct_name,
       count(projectdescription) as n_description,
       count(startdate) as n_start,
       count(stopdate) as n_stop
  from project;
/*
 count | n_name | n_distinct_name | n_description | n_start | n_stop
-------+--------+-----------------+---------------+---------+--------
   261 |    261 |             256 |           234 |      73 |     70
*/
```

```sql
select projectname,
       count(*),
       array_agg(project_id order by project_id)
  from project
  group by projectname
  having 1 < count(*);
/*
           projectname           | count |      array_agg
---------------------------------+-------+---------------------
 Congaree River Floodplain       |     2 | {10544,10555}
 FMNF - NatureServe              |     2 | {10515,10533}
 Longleaf - Fall-line Sandhills  |     3 | {10520,10522,10541}
 Pawnee Grassland Classification |     2 | {10517,10558}
*/
```


# Roles (ro: aux_role)

```sql
select 'ar.' || role_id as ar_code,
       rolecode
  from aux_role
  order by role_id;
/*
 ar_code |       rolecode
---------+-----------------------
 ar.16   | Author
 ar.17   | Contact
 ar.18   | PI
 ar.19   | Data Manager
 ar.34   | Classifier
 ar.36   | Plot author
 ar.38   | Co-PI
 ar.39   | Computer (automated)
 ar.40   | Consultant
 ar.43   | Field assistant
 ar.44   | Guide
 ar.45   | Land owner
 ar.46   | Not specified
 ar.47   | Not specified/Unknown
 ar.48   | Passive observer
 ar.50   | Plot contributor
 ar.51   | Publication author
 ar.53   | Research advisor
 ar.54   | System manager
 ar.55   | Taxonomist
 ar.56   | Data aggregator
*/
```

```sql
select 'ar.' || role_id as ar_code,
       rolecode,
       count(*)
  from projectcontributor
  left join aux_role using (role_id)
  group by role_id, rolecode
  order by count(*) desc;
/*
 ar_code |      rolecode      | count
---------+--------------------+-------
 ar.18   | PI                 |   146
 ar.16   | Author             |    17
 ar.17   | Contact            |    10
 ar.38   | Co-PI              |     8
 ar.19   | Data Manager       |     2
 ar.53   | Research advisor   |     2
         |                    |     2
 ar.51   | Publication author |     1
 ar.36   | Plot author        |     1
 ar.56   | Data aggregator    |     1
 ar.43   | Field assistant    |     1
*/
```

```sql
select 'ar.' || role_id as ar_code,
       rolecode,
       count(*)
  from observationcontributor
  left join aux_role using (role_id)
  group by role_id, rolecode
  order by count(*) desc;
/*
       rolecode        | count
-----------------------+-------
 Plot author           | 63242
 Field assistant       | 45591
 Author                | 19965
 PI                    | 18583
 Plot contributor      |  5950
 Not specified/Unknown |  4343
 Data aggregator       |  3538
 Research advisor      |  2878
 Co-PI                 |   662
 Data Manager          |   185
 Guide                 |    42
 Taxonomist            |    41
 Land owner            |     1
*/
```

```sql
select 'ar.' || role_id as ar_code,
       rolecode,
       count(*)
  from classcontributor
  left join aux_role using (role_id)
  group by role_id, rolecode
  order by count(*) desc;
/*
       rolecode       | count
----------------------+-------
 Classifier           | 44125
 Data aggregator      |  3538
 Author               |   567
                      |   344
 Computer (automated) |     9
 Data Manager         |     1
*/
```

```sql
select 'ar.' || role_id as ar_code,
       rolecode,
       count(*)
  from taxoninterpretation
  left join aux_role using (role_id)
  group by role_id, rolecode
  order by count(*) desc;
/*
     rolecode     |  count
------------------+---------
 Data Manager     | 1044926
 Plot author      |  975944
 PI               |  170741
 Not specified    |  170299
 Author           |  103122
 Data aggregator  |   58921
 Taxonomist       |    1779
 Plot contributor |     532
*/
```

```sql
select 'ar.' || role_id as ar_code,
       rolecode,
       count(*)
  from observationsynonym
  left join aux_role using (role_id)
  group by role_id, rolecode
  order by count(*) desc;
/*
   rolecode   | count
--------------+-------
 Data Manager |  3814
*/
```