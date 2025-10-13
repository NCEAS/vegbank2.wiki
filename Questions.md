#### Concept names
_This applies to both plants and communities_

- What is special about the name attached directly to the concept record?
- Given that most concepts have multiple usages, and each usage has a name, what is the expected relationship between the (directly linked) concept name and the usage names?

#### Concept status
_This applies to both plants and communities_

- Presumably at the time of (new) concept upload, we only need to support one status record per (new) concept
- Do we need to provide a way to create a new status record? Who and when? What happens to the old one?
- In the case of multiple status records, do we ever need to _return_ more than one? Is just the most recent one sufficient?
- What if it's a "historical" query, i.e. could there be a desire to known what the status was sometime in the past, like at the time of observation record creation?

#### Community correlations

The `commCorrelation` table (currently 34,377 records) documents a particular relationship between two community concepts. Questions:

- Why does `commCorrelation` link `commConcept`<-->`commStatus`, rather than `commConcept`<-->`commConcept`?
  - Note: In all current cases, the referenced `commStatus` points to a different `commConcept` than the one referenced directly by the `commCorrelation` record (which makes sense, but isn't enforced by the DB). Moreover, there are no cases where 
- Does it matter which one is linked via `commConcept` and which as `commStatus`?
- What do we want to store here?
- Do we need to support adding new correlations independently of adding new concepts, or is sufficient to expose this only at the time of adding new concepts (which can, via the loader tables, be correlated either to existing concepts in VegBank or to other new concepts being loaded).

#### How much can we simplify what we `party` information we load and store?

* Ditch `partyMember` table. It has zero records.
* Do we need all of the columns of `party` (which currently has 4,038 records)?
  - `organizationname`, `surname`, `givenname`, and maybe `middlename` all seem reasonable
  - `email` is populated for 324 parties
  - `currentname_id` is _always_ null
  - `salutation` is null in all but 1 case
  - `contactinstructions` is null in all by 4 cases, 3 of which are organization URLs and 1 is uninformative
  - `partytype` is "person" in 102 cases, and null otherwise
  - What do we want to do with `partyPublic`?
  - Add [ORCID](https://orcid.org/) field?
  - Add [ROR](https://ror.org/) field?
* What `address` information do we want to capture, if any?
  - Current schema has separate `address` table with 622 entries
  - No parties have more than one address, which means current data could be a captured in the `party` table
  - 268 parties have no email in the `party` table, but do have email in the `address` table. (Plus 13 records with email in both tables; in all cases, the two email addresses are identical)
  - `phonetype` is usually "work"/"Work", less often "Not specified" and "Cell" in 2 cases
* What `telephone` information do we want to capture, if any?
  - Current schema has separate `telephone` table with 404 entries
  - No parties have more than one telephone, which means current data could be a field in the `party` table
  - `phonetype` is usually "work"/"Work", less often "Not specified" and "Cell" in 2 cases

#### Denorm / calculated fields

The original VegBank application maintains a number of denormalized and calculated fields for performance reasons, beyond what is documented in the [ERD](http://vegbank.org/vegdocs/design/erd/vegbank_erd.pdf). We need to either live without them, or introduce logic somewhere for keeping them updated. 

- Embargo info
  - `plot.emb_plot`
  - `observation.emb_observation`
  - `disturbanceobs.emb_disturbanceobs`
  - `soilobs.emb_soilobs`
  - `commclass.emb_commclass`
  - `classcontributor.emb_classcontributor`
  - `comminterpretation.emb_comminterpretation`
  - `taxonobservation.emb_taxonobservation`
  - `taxonimportance.emb_taxonimportance`
  - `stemcount.emb_stemcount`
  - `stemlocation.emb_stemlocation`
  - `taxoninterpretation.emb_taxoninterpretation`
  - `taxonalt.emb_taxonalt`
- Plant concept info
  - `plantconcept.plantname` (set from plantname)
  - `plantconcept.d_currentaccepted` (set from plantstatus where (stopdate is null OR stopdate>now()) AND lower(plantconceptstatus)='accepted'))
  - `plantusage.plantconcept_id` (set from plantstatus)
  - `plantusage.plantname` (set from plantname)
  - `plantusage.party_id` (set from plantstatus)
- Plant concept info
  - `commconcept.commname` (set from commname)
  - `commconcept.d_currentaccepted` (set from commstatus where (stopdate is null OR stopdate>now()) AND lower(commconceptstatus)='accepted'))
  - `commusage.commconcept_id` (set from commstatus)
  - `commusage.commname` (set from commname)
  - `commusage.party_id` (set from commstatus)
- Observation denorms
  - `comminterpretation.commname` (set from commname)
  - `plot.country`: set to min(placename) from namedplace via place where placesystem='area|country|territory'
  - `plot.stateProvince`: set to min(placename) from namedplace via place where placesystem='region|state|province'
  - `stratum.stratummethod_id`: set to stratummethod_id from stratumtype
  - `stratum.stratumname`: set to stratumname from stratumtype
  - `taxonimportance.stratumheight`: set to stratumheight from stratum
  - `taxonimportance.stratumbase`: set to stratumbase from stratum
- Observation counts (calculated fields)
  - `commConcept.d_obscount`: set to count(distinct observation_id) from view_notemb_taxonobservation via taxoninterpretation
  - `plantConcept.d_obscount`: set to count(distinct observation_id) from view_notemb_commclass via comminterpretation
  - `namedPlace.d_obscount`: set to count(1) from place
  - `party.d_obscount`: set to countallcontrib from view_browseparty_all_count
  - `project.d_obscount`: set to count(1) from view_notemb_observation
  - `project.d_lastPlotAddedDate` set to max(dateentered) from view_notemb_observation
  - `taxonimportance.coverCode`: set via [multi-step logic](https://github.com/NCEAS/vegbank/blob/master/src/java/org/vegbank/common/SQLStore.properties#L1713)!
- _(more TBD -- see [starting here](https://github.com/NCEAS/vegbank/blob/master/src/java/org/vegbank/common/SQLStore.properties#L1728))_
