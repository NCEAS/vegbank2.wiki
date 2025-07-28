# Empty tables

- note
- partymember
- referencealtident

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