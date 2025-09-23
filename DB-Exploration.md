# Rough content check

```sql
SELECT ns.nspname AS schema,
       c.relname AS table,
       c.reltuples::int AS n_rows
  FROM pg_class AS c
  LEFT JOIN pg_namespace AS ns ON ns.oid = c.relnamespace
  WHERE nspname NOT IN ('pg_catalog', 'information_schema')
    AND relkind = 'r'
  ORDER BY c.relname;
/*
 schema |              table              | n_rows
--------+---------------------------------+---------
 public | address                         |     622
 public | aux_role                        |      21
 public | classcontributor                |   48584
 public | commclass                       |  102425
 public | commconcept                     |   38961
 public | commcorrelation                 |   34377
 public | comminterpretation              |  102951
 public | commlineage                     |      -1
 public | commname                        |  123701
 public | commstatus                      |   39041
 public | commusage                       |  146761
 public | coverindex                      |     398
 public | covermethod                     |      31
 public | dba_confidentialitystatus       |       8
 public | dba_cookie                      |      19
 public | dba_cookielabels                |      19
 public | dba_datacache                   |       9
 public | dba_datamodelversion            |       1
 public | dba_dbstatstime                 |    2658
 public | dba_fielddescription            |    1190
 public | dba_fieldlist                   |    1731
 public | dba_onerow                      |       1
 public | dba_preassignacccode            | 2233737
 public | dba_tabledescription            |     110
 public | definedvalue                    |   49566
 public | disturbanceobs                  |   37531
 public | embargo                         |    1502
 public | flyway_schema_history           |      13
 public | graphic                         |      -1
 public | keywords                        | 2050885
 public | keywords_extra                  |  224745
 public | namedplace                      |   64563
 public | namedplacecorrelation           |   64722
 public | note                            |      -1
 public | notelink                        |      -1
 public | observation                     |  115624
 public | observationcontributor          |  165021
 public | observationsynonym              |    3814
 public | party                           |    4038
 public | partymember                     |      -1
 public | place                           |  234827
 public | plantconcept                    |  293172
 public | plantcorrelation                |  131380
 public | plantlineage                    |      -1
 public | plantname                       |  450175
 public | plantstatus                     |  273779
 public | plantusage                      |  931997
 public | plot                            |  115277
 public | project                         |     261
 public | projectcontributor              |     191
 public | reference                       |     470
 public | referencealtident               |      -1
 public | referencecontributor            |     206
 public | referencejournal                |     220
 public | referenceparty                  |     152
 public | revision                        |   39607
 public | soilobs                         |   66900
 public | soiltaxon                       |   34610
 public | stemcount                       |  600241
 public | stemlocation                    |    8371
 public | stratum                         |  347097
 public | stratummethod                   |      21
 public | stratumtype                     |     204
 public | taxonalt                        |     768
 public | taxonimportance                 | 3604899
 public | taxoninterpretation             | 2526264
 public | taxonobservation                | 1884790
 public | telephone                       |     404
 public | temp_ks_commconcept_acccodelist |     625
 public | temptbl_std_commnames           |   24099
 public | temptbl_std_plantnames          |  293137
 public | usercertification               |     108
 public | userdataset                     |     590
 public | userdatasetitem                 | 1426162
 public | userdefined                     |      35
 public | usernotify                      |      -1
 public | userpermission                  |      -1
 public | userpreference                  |      -1
 public | userquery                       |      -1
 public | userrecordowner                 |      -1
 public | userregionalexp                 |      -1
 public | usr                             |    1047
(82 rows)
*/
```

- commlineage
- plantlineage
- partymember
- referencealtident
- note

# Community Concepts (cc: commconcept)

## Core community concept query

Note that this returns only the most recent community status record, and in the (unlikely?) event that the concept has multiple usage records with the same class system (e.g., "Code"), only the last record is returned in the `usages` object.

```sql
WITH cn AS (
  SELECT commconcept_id,
         JSONB_OBJECT_AGG(classsystem, RTRIM(commname)) AS usages
    FROM commusage
    GROUP BY commconcept_id
), cs AS (
  SELECT *
  FROM (
    SELECT
        *,
        ROW_NUMBER() OVER(PARTITION BY commconcept_id
                          ORDER BY startdate DESC) as rn
    FROM
        commstatus)
  WHERE rn = 1
)
SELECT 'cc.' || cc.commconcept_id AS cc_code,
       cc.commname AS comm_name,
       cn.usages ->> 'Code' AS comm_code,
       cc.commdescription AS comm_description,
       'rf.' || cc.reference_id AS concept_rf_code,
       rf_cc.shortname AS concept_rf_name,
       'rf.' || cs.reference_id AS status_rf_code,
       rf_cs.shortname AS status_rf_name,
       COALESCE(cn.usages, '{}'::jsonb) AS usages,
       cc.d_obscount as obs_count,
       cs.commlevel AS comm_level,
       cs.commconceptstatus AS status,
       cs.startdate AS start_date,
       cs.stopdate AS stop_date,
       (cs.stopdate IS NULL OR now() < cs.stopdate) AND
         LOWER(cs.commconceptstatus) = 'accepted' AS current_accepted,
       'py.' || py.party_id AS py_code,
       COALESCE(py.surname, py.organizationname) AS party,
       cs.commpartycomments AS comm_party_comments,
       'cc.' || cs.commparent_id AS parent_cc_code,
       pa.commname AS parent_name,
       COALESCE(children, '{}'::jsonb) AS children
  FROM commconcept cc
  LEFT JOIN cn USING (commconcept_id)
  LEFT JOIN cs USING(commconcept_id)
  LEFT JOIN commconcept pa ON (pa.commconcept_id = cs.commparent_id)
  LEFT JOIN reference rf_cc ON cc.reference_id = rf_cc.reference_id
  LEFT JOIN reference rf_cs ON cs.reference_id = rf_cs.reference_id
  LEFT JOIN party py ON py.party_id = cs.party_id
  LEFT JOIN (
    SELECT commparent_id AS parent_id,
           JSONB_OBJECT_AGG('cc.' || commconcept_id, commname) AS children
      FROM commstatus ch_status
      JOIN commconcept ch_concept USING (commconcept_id)
      GROUP BY commparent_id
    ) children ON children.parent_id = cc.commconcept_id
  WHERE cc.commconcept_id = 51388;
/*
cc_code             | cc.51388
comm_name           | Arctostaphylos glauca Chaparral Alliance
comm_code           | A3866
comm_description    | This shrubland alliance is dominated by ... <truncated>
concept_rf_code     | rf.36553
concept_rf_name     | NatureServe Biotics 2019
status_rf_code      | rf.36553
status_rf_name      | NatureServe Biotics 2019
usages              | {"UID": "ELEMENT_GLOBAL.2.899917", "Code": "A3866", "Common": "Bigberry Manzanita Chaparral", "Scientific": "Arctostaphylos glauca Chaparral Alliance", "Translated": "Bigberry Manzanita Chaparral Alliance"}
obs_count           | 3
comm_level          | Alliance
status              | accepted
start_date          | 2014-12-17 16:00:00-08
stop_date           |
current_accepted    | t
py_code             | py.512
party               | NatureServe
comm_party_comments |
parent_cc_code      | cc.52373
parent_name         | Adenostoma fasciculatum - Ceanothus cuneatus - Arctostaphylos viscida Xeric Chaparral Group
children            | {"cc.44275": "Arctostaphylos glauca Shrubland", "cc.44774": "Adenostoma fasciculatum - Arctostaphylos glauca Shrubland"}
*/
```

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
 f              | accepted     | f           |      2213 |            2100 -- Current accepted non-NVC **note duplicates**
 f              | undetermined | f           |      1133 |            1133 -- Current undetermined non-NVC
*/
```

Let's navigate up the NVC hierarchy for a given Association (visible [here](http://vegbank.org/vegbank/views/commconcept_detail.jsp?view=std&wparam=44457&entity=commconcept) on the original VegBank website):
```sql
WITH RECURSIVE h AS (
  SELECT cs.commstatus_id,
         cs.commconcept_id,
         cs.commparent_id
    FROM commstatus cs
    WHERE commconcept_id = 44457
  UNION
  SELECT cs.commstatus_id,
         cs.commconcept_id,
         cs.commparent_id
    FROM commstatus cs
    JOIN h ON cs.commconcept_id = h.commparent_id
)
SELECT 'cc.' || cc.commconcept_id AS cc_code,
       cs.commlevel,
       cu.commname,
       cc.commname,
       cs.commconceptstatus AS status,
       py.accessioncode AS cs_py_code
  FROM h
  JOIN commconcept cc USING (commconcept_id)
  JOIN commstatus cs USING (commstatus_id)
  LEFT JOIN party py USING (party_id)
  LEFT JOIN commusage cu USING (commstatus_id)
  WHERE cu.classsystem = 'Code'
    AND cu.usagestop IS NULL;
/*
 cc_code  |  commlevel  |  commname  |                                                commname                                                |  status  |      cs_py_code
----------+-------------+------------+--------------------------------------------------------------------------------------------------------+----------+-----------------------
 cc.44457 | Association | CEGL003173 | Sequoia sempervirens - Pseudotsuga menziesii Forest                                                    | accepted | VB.Py.512.NATURESERVE
 cc.51026 | Alliance    | A3403      | Sequoia sempervirens Forest Alliance                                                                   | accepted | VB.Py.512.NATURESERVE
 cc.52364 | Group       | G235       | Sequoia sempervirens Forest Group                                                                      | accepted | VB.Py.512.NATURESERVE
 cc.52780 | Macrogroup  | M024       | Tsuga heterophylla - Picea sitchensis - Sequoia sempervirens Rainforest Macrogroup                     | accepted | VB.Py.512.NATURESERVE
 cc.53539 | Division    | D192       | Pseudotsuga menziesii - Tsuga heterophylla - Tsuga mertensiana Vancouverian Forest & Woodland Division | accepted | VB.Py.512.NATURESERVE
 cc.53533 | Formation   | F008       | Cool Temperate Forest & Woodland Formation                                                             | accepted | VB.Py.512.NATURESERVE
 cc.53515 | Subclass    | S15        | Temperate & Boreal Forest & Woodland Subclass                                                          | accepted | VB.Py.512.NATURESERVE
 cc.53473 | Class       | C01        | Mesomorphic Tree Vegetation Class                                                                      | accepted | VB.Py.512.NATURESERVE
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

## Community correlations

```sql
SELECT cr.commcorrelation_id,
       cc1.commconcept_id,
       cc1.commname,
       cr.commconvergence,
       cc2.commconcept_id,
       cc2.commname,
       cr.correlationstart,
       cr.correlationstop
  FROM commcorrelation cr
  JOIN commconcept cc1 USING (commconcept_id)
  JOIN commstatus cs USING (commstatus_id)
  JOIN commconcept cc2 ON cc2.commconcept_id = cs.commconcept_id
  ORDER BY cc1.commconcept_id
  LIMIT 20;
/*
 commcorrelation_id | commconcept_id | commname | commconvergence | commconcept_id |                                              commname                                              |    correlationstart    | correlationstop
--------------------+----------------+----------+-----------------+----------------+----------------------------------------------------------------------------------------------------+------------------------+-----------------
              34253 |            774 | A.1003   | similar         |          50463 | Salix commutata Wet Shrubland Alliance                                                             | 2019-04-30 17:00:00-07 |
              34264 |            783 | A.1011   | similar         |          50464 | Cephalanthus occidentalis Shrub Swamp Alliance                                                     | 2019-04-30 17:00:00-07 |
              25562 |            788 | A.1016   | similar         |          50465 | Cornus amomum - Salix candida - Aronia melanocarpa Tall Shrub Fen Alliance                         | 2019-04-30 17:00:00-07 |
              34263 |            790 | A.1018   | similar         |          50466 | Vaccinium corymbosum Peat Shrubland Alliance                                                       | 2019-04-30 17:00:00-07 |
              34262 |            795 | A.1023   | similar         |          50467 | Iva frutescens Tidal Shrub Salt Marsh Alliance                                                     | 2019-04-30 17:00:00-07 |
              25561 |            798 | A.1026   | similar         |          50468 | Borrichia frutescens Tidal Shrub Salt Marsh Alliance                                               | 2019-04-30 17:00:00-07 |
              34261 |            799 | A.1029   | similar         |          50469 | Vachellia farnesiana - Opuntia dillenii - Lycium carolinianum var. quadrifidum Dune Scrub Alliance | 2019-04-30 17:00:00-07 |
              34260 |            802 | A.1032   | similar         |          50470 | Glossopetalon spinescens Shrubland Alliance                                                        | 2019-04-30 17:00:00-07 |
              25560 |            803 | A.1033   | similar         |          50471 | Celtis laevigata - Rhus trilobata Wet Shrubland Alliance                                           | 2019-04-30 17:00:00-07 |
              34259 |            812 | A.1041   | similar         |          50472 | Sarcobatus vermiculatus Shrubland Alliance                                                         | 2019-04-30 17:00:00-07 |
              25559 |            815 | A.1044   | similar         |          50473 | Chilopsis linearis - Psorothamnus spinosus Desert Wash Scrub Alliance                              | 2019-04-30 17:00:00-07 |
              33504 |            817 | A.1046   | similar         |          50474 | Sarcobatus vermiculatus Intermountain Wet Shrubland Alliance                                       | 2019-04-30 17:00:00-07 |
              34257 |            819 | A.1049   | similar         |          50475 | Juniperus virginiana - Rhus aromatica Alkaline Bedrock Shrubland Alliance                          | 2019-04-30 17:00:00-07 |
              34256 |            824 | A.1054   | similar         |          50476 | Zenobia pulverulenta - Lyonia lucida Shrub Pocosin Alliance                                        | 2019-04-30 17:00:00-07 |
              34255 |            831 | A.1061   | similar         |          50477 | Chrysoma pauciflosculosa - Schizachyrium maritimum Dune Scrub Alliance                             | 2019-04-30 17:00:00-07 |
              25558 |            832 | A.1062   | similar         |          50478 | Hudsonia tomentosa Dune Dwarf-shrubland Alliance                                                   | 2019-04-30 17:00:00-07 |
              25557 |            847 | A.1078   | similar         |          50479 | Empetrum nigrum Alpine Dwarf-shrubland Alliance                                                    | 2019-04-30 17:00:00-07 |
              34271 |            857 | A.1087   | similar         |          50480 | Hudsonia tomentosa / Paronychia argyrocoma Riverscour Alliance                                     | 2019-04-30 17:00:00-07 |
              25536 |            869 | A.1098   | similar         |          50481 | Artemisia rothrockii Shrubland Alliance                                                            | 2019-04-30 17:00:00-07 |
              34238 |            878 | A.1105   | similar         |          50482 | Artemisia nova Shrubland Alliance                                                                  | 2019-04-30 17:00:00-07 |
*/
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

# Plant Concepts

Sample query to pull each plant concept with a handful of attributes including the reference, the various plant names (in a JSON string), the most recent plant status details, some status party info, and its parent and children (if any). Sample record below corresponds to [this plant concept](http://vegbank.org/vegbank/views/plantconcept_detail.jsp?view=detail&wparam=117236&entity=plantconcept&params=117236) as depicted on the current VegBank website.
```sql
WITH pn AS (
  SELECT plantconcept_id,
         JSONB_OBJECT_AGG(classsystem, RTRIM(plantname)) AS usages
    FROM plantusage
    GROUP BY plantconcept_id
), ps AS (
  SELECT *
  FROM (
    SELECT
        *,
        ROW_NUMBER() OVER(PARTITION BY plantconcept_id
                          ORDER BY startdate DESC) as rn
    FROM
        plantstatus)
  WHERE rn = 1
)
SELECT 'pc.' || pc.plantconcept_id AS pc_code,
       pc.plantname AS plant_name,
       pn.usages ->> 'Code' AS plant_code,
       pc.plantdescription AS plant_description,
       'rf.' || pc.reference_id AS concept_rf_code,
       rf_pc.shortname AS concept_rf_name,
       'rf.' || ps.reference_id AS status_rf_code,
       rf_ps.shortname AS status_rf_name,
       COALESCE(pn.usages, '{}'::jsonb) AS usages,
       pc.d_obscount as obs_count,
       ps.plantlevel AS plant_level,
       ps.plantconceptstatus AS status,
       ps.startdate AS start_date,
       ps.stopdate AS stop_date,
       (ps.stopdate IS NULL OR now() < ps.stopdate) AND
         LOWER(ps.plantconceptstatus) = 'accepted' AS current_accepted,
       'py.' || py.party_id AS py_code,
       coalesce(py.surname, py.organizationname) AS party,
       ps.plantpartycomments AS plant_party_comments,
       'pc.' || ps.plantparent_id AS parent_pc_code,
       pa.plantname AS parent_name,
       COALESCE(children, '{}'::jsonb) AS children
  FROM plantconcept pc
  LEFT JOIN pn USING (plantconcept_id)
  LEFT JOIN ps USING(plantconcept_id)
  LEFT JOIN plantconcept pa ON (pa.plantconcept_id = ps.plantparent_id)
  LEFT JOIN reference rf_pc ON pc.reference_id = rf_pc.reference_id
  LEFT JOIN reference rf_ps ON ps.reference_id = rf_ps.reference_id
  LEFT JOIN party py ON py.party_id = ps.party_id
  LEFT JOIN (
    SELECT plantparent_id AS parent_id,
           JSONB_OBJECT_AGG('pc.' || plantconcept_id, plantname) AS children
      FROM plantstatus ch_status
      JOIN plantconcept ch_concept USING (plantconcept_id)
      GROUP BY plantparent_id
    ) children ON children.parent_id = pc.plantconcept_id
  WHERE pc.plantconcept_id = 117236;
/*
pc_code              | pc.117236
plant_name           | Artemisia arctica Less.
plant_code           | ARAR9
plant_description    |
concept_rf_code      | rf.37
concept_rf_name      | USDA Plants 2011
status_rf_code       | rf.37
status_rf_name       | USDA Plants 2011
usages               | {"Code": "ARAR9", "Scientific": "Artemisia arctica Less.", "English Common": "boreal sagebrush", "Scientific without authors": "Artemisia arctica"}
obs_count            | 11
plant_level          | Species
status               | accepted
start_date           | 2011-08-25 00:00:00-07
stop_date            |
current_accepted     | t
py_code              | py.511
party                | USDA-NRCS-PLANTS
plant_party_comments |
parent_pc_code       | pc.117216
parent_name          | Artemisia L.
children             | {"pc.117237": "Artemisia arctica Less. ssp. arctica", "pc.117242": "Artemisia arctica Less. ssp. beringensis (Hultén) Hultén", "pc.117244": "Artemisia arctica Less. ssp. comata (Rydb.) Hultén"}
*/
```

How many plant concept records, plant concept records with at least one observation, and total plot observations by reference?
```sql
SELECT COALESCE(rf.shortname, rf.title) AS reference_name,
       COUNT(*) AS n_concepts,
       SUM(CAST(0 < pc.d_obscount AS int)) AS n_concepts_with_obs,
       SUM(pc.d_obscount) AS n_plotobs
  FROM plantconcept pc
  JOIN reference rf USING (reference_id)
  GROUP BY coalesce(rf.shortname, rf.title)
  ORDER BY COUNT(*) DESC
/*
                      reference_name                       | n_concepts | n_concepts_with_obs | n_plotobs
-----------------------------------------------------------+------------+---------------------+-----------
 USDA Plants 2002                                          |      91238 |               10117 |    755912
 USDA Plants 2015                                          |      91099 |                 190 |      2321
 USDA Plants 2011                                          |      90576 |                 438 |      3589
 Weakley 2015                                              |      10534 |                5130 |    549300
 Weakley Jan 1, 2006                                       |       4906 |                4906 |    644556
 Flora of Virginia 2012                                    |       2223 |                2223 |    158317
 WV NHP Database                                           |        592 |                 592 |      5694
 Cronquist, A. 1981.                                       |        357 |                  20 |      5941
 Virginia Division of Natural Heritage Plots Database 2015 |        299 |                 299 |     12096
 Nominal concept only                                      |        256 |                 256 |      3851
 USDA PLANTS 2006                                          |        243 |                 243 |      8867
 Weakley 2005 PhD                                          |        198 |                 198 |      6259
 Anderson, L. et al. 1990.                                 |         90 |                   6 |       262
 Hale, M. 1983.                                            |         84 |                   0 |         0
 Kartesz 1999 (BONAP)                                      |         77 |                  77 |       938
 Schuster, R. 1966.                                        |         57 |                   1 |        57
 Hawksworth, D.L. et al. 1995.                             |         50 |                   1 |        11
 Gifford, E., and A. Foster. 1989. (1)                     |         39 |                   0 |         0
 Wikipedia                                                 |         32 |                  32 |       184
 UNKNOWN                                                   |         28 |                  26 |       152
 Tryon, R. and A. Tryon. 1982.                             |         25 |                   0 |         0
 AlgaeBase version 2.1.                                    |         22 |                  10 |        25
 Weakley 2012-Sep                                          |         17 |                  17 |        87
 weakley 2008                                              |         17 |                  17 |        65
 dictionary.reference.com                                  |         10 |                  10 |        77
 Hawksworth, D.L. 1994.                                    |         10 |                   0 |         0
 Sharp, A.J., Crum, H., and P.M. Eckel. 1994.              |         10 |                   1 |      1414
 USDA PLANTS accepted current                              |         10 |                  10 |       204
 weakley 2006                                              |          9 |                   9 |        18
 USDA Plants 2020                                          |          7 |                   7 |       702
                                                           |          7 |                   7 |        29
 Flora North America (Stone 1997)                          |          5 |                   5 |        26
 Flora of the Bahama Archipelago (Correll and Correll)     |          5 |                   5 |        31
 J. Allison Vascular Flora of the Ketona Dolomite Outcrops |          4 |                   4 |         8
 Weakley 2010                                              |          4 |                   4 |         9
 Greuter, W. et al. 1993. (Vol. 126: 67)                   |          4 |                   0 |         0
 Rothwell, G.W. and R.A. Stockey. 1994.                    |          4 |                   0 |         0
 Raven, P.H., Evert, R.F., and S.E. Eichhorn. 1986.        |          3 |                   1 |      5635
 Radford et al 1968                                        |          3 |                   3 |        15
 Greuter, W. et al. 1994.                                  |          3 |                   1 |        10
 Hale, M. 1966.                                            |          2 |                   0 |         0
 Gifford, E., and A. Foster. 1989. (2)                     |          1 |                   0 |         0
 USDA Plants 2010                                          |          1 |                   1 |         1
 ITIS 2010                                                 |          1 |                   1 |         1
 ITIS 2015                                                 |          1 |                   1 |        32
 Weakley Flora                                             |          1 |                   1 |         1
 dictionary                                                |          1 |                   1 |         7
 Weakly, Jan. 2007                                         |          1 |                   1 |        32
 wikipedia                                                 |          1 |                   1 |         3
 Crum, H. & L. Anderson. 1981.                             |          1 |                   0 |         0
 Wunderlin and Hansen 2011                                 |          1 |                   1 |         3
 USDA Plants 1996                                          |          1 |                   1 |         1
 Greuter, W. et al. 1993. (Vol. 126)                       |          1 |                   0 |         0
 Crum, H. 1991.                                            |          1 |                   0 |         0
*/
```

Check out example of correlated concepts
```sql
SELECT rf.shortname AS reference,
       pc.plantname AS name,
       pu1.plantname AS code,
       pr.plantconvergence,
       pu.plantname AS correlated_code
  FROM plantcorrelation pr
  JOIN plantconcept pc USING (plantconcept_id)
  JOIN reference rf USING (reference_id)
  JOIN plantusage pu1 ON pu1.plantconcept_id = pc.plantconcept_id
                     AND pu1.classsystem = 'Code'
                     AND pu1.plantname = 'ABOV'
  JOIN plantstatus ps ON ps.plantstatus_id = pr.plantstatus_id
  JOIN plantusage pu ON pu.plantconcept_id = ps.plantconcept_id
  WHERE pu.classsystem = 'Code';
/*
    reference     |                name                | code | plantconvergence | correlated_code
------------------+------------------------------------+------+------------------+-----------------
 USDA Plants 2015 | Abildgaardia ovata                 | ABOV | undetermined     | FIOV
 USDA Plants 2015 | Abildgaardia ovata                 | ABOV | undetermined     | CYMO10
 USDA Plants 2015 | Abildgaardia ovata                 | ABOV | undetermined     | ABMO4
 USDA Plants 2015 | Abildgaardia ovata                 | ABOV | undetermined     | FIMO2
 USDA Plants 2002 | Abildgaardia ovata (Burm. f.) Kral | ABOV | undetermined     | FIOV
 USDA Plants 2002 | Abildgaardia ovata (Burm. f.) Kral | ABOV | undetermined     | CYMO10
 USDA Plants 2002 | Abildgaardia ovata (Burm. f.) Kral | ABOV | undetermined     | FIMO2
 USDA Plants 2002 | Abildgaardia ovata (Burm. f.) Kral | ABOV | undetermined     | ABMO4
 USDA Plants 2011 | Abildgaardia ovata (Burm. f.) Kral | ABOV | undetermined     | ABMO4
 USDA Plants 2011 | Abildgaardia ovata (Burm. f.) Kral | ABOV | undetermined     | CYMO10
 USDA Plants 2011 | Abildgaardia ovata (Burm. f.) Kral | ABOV | undetermined     | FIMO2
 USDA Plants 2011 | Abildgaardia ovata (Burm. f.) Kral | ABOV | undetermined     | FIOV
*/
```

Note there are 18 plant concepts with 2 plant status records (and none with more than 2). Of these, 17 do not appear to be informative (9 "Cryptogammic crust" and 8 "Lichen"), and only one appears to reflect a true status change of a species concept from _accepted_ to _not accepted_:
```sql
SELECT pc.plantconcept_id,
       pc.plantname,
       rf.shortname,
       ps.plantconceptstatus,
       ps.startdate,
       ps.stopdate
  FROM plantconcept pc
  JOIN plantstatus ps USING (plantconcept_id)
  JOIN reference rf ON rf.reference_id = pc.reference_id
  WHERE plantconcept_id IN (
    SELECT pc.plantconcept_id
      FROM plantconcept pc
      JOIN plantstatus ps USING (plantconcept_id)
      GROUP BY plantconcept_id
      HAVING 1 < count(*))
  ORDER BY plantname,
           pc.plantconcept_id,
           ps.startdate;
/*
 plantconcept_id |              plantname              |    shortname     | plantconceptstatus |       startdate        |        stopdate
-----------------+-------------------------------------+------------------+--------------------+------------------------+------------------------
          204384 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          204384 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-07-28 03:26:06-07 |
          204393 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          204393 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-07-28 03:26:06-07 |
          204403 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          204403 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-07-28 03:26:06-07 |
          204410 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          204410 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-07-28 03:26:06-07 |
          204416 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          204416 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-07-28 03:26:06-07 |
          204422 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          204422 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-07-28 03:26:06-07 |
          204426 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          204426 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-07-28 03:26:06-07 |
          204430 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          204430 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-07-28 03:26:06-07 |
          204432 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          204432 | Cryptogammic crust                  | Wikipedia        | undetermined       | 2015-07-28 03:26:06-07 |
           92990 | Dichanthium caricosum (L.) A. Camus | USDA Plants 1996 | accepted           | 1996-01-01 00:00:00-08 | 1999-12-31 00:00:00-08
           92990 | Dichanthium caricosum (L.) A. Camus | USDA Plants 1996 | not accepted       | 1999-12-31 00:00:00-08 |
          204386 | Lichen                              | Wikipedia        | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          204386 | Lichen                              | Wikipedia        | undetermined       | 2015-07-28 03:26:06-07 |
          204391 | Lichen                              | Wikipedia        | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          204391 | Lichen                              | Wikipedia        | undetermined       | 2015-07-28 03:26:06-07 |
          204398 | Lichen                              | Wikipedia        | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          204398 | Lichen                              | Wikipedia        | undetermined       | 2015-07-28 03:26:06-07 |
          204406 | Lichen                              | Wikipedia        | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          204406 | Lichen                              | Wikipedia        | undetermined       | 2015-07-28 03:26:06-07 |
          204413 | Lichen                              | Wikipedia        | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          204413 | Lichen                              | Wikipedia        | undetermined       | 2015-07-28 03:26:06-07 |
          204420 | Lichen                              | Wikipedia        | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          204420 | Lichen                              | Wikipedia        | undetermined       | 2015-07-28 03:26:06-07 |
          204428 | Lichen                              | Wikipedia        | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          204428 | Lichen                              | Wikipedia        | undetermined       | 2015-07-28 03:26:06-07 |
          401165 | Lichen                              |                  | undetermined       | 2015-06-24 10:06:24-07 | 2015-07-28 03:26:06-07
          401165 | Lichen                              |                  | undetermined       | 2015-07-28 03:26:06-07 |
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